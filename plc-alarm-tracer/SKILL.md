---
name: "plc-alarm-tracer"
description: "HMI 알람명·PLC 주소·IO로 LS XG5000(.xgwx) 래더를 역추적해 원인 입력 IO를 찾고 관련 매뉴얼을 찾아준다. 알람 사진, '알람 추적', 'PLC 추적', 'EOCR 트립', '%MW 주소' 요청에 사용."
---

# PLC 알람 역추적 + 매뉴얼 찾기

현장 HMI 알람(사진·알람명·주소)이나 PLC IO를 받으면, 구글드라이브에 있는 LS ELECTRIC XG5000 프로젝트(.xgwx)를 풀어서 그 알람을 켜는 래더 렁을 찾는다. 조건 접점을 거꾸로 따라가 **최종 입력 IO(센서·EOCR·리밋 등)** 까지 내려가고, 관련 매뉴얼도 찾아서 점검 순서를 정리한다.

## 0. 래더 DB 먼저 확인 (구글드라이브 `PLC_래더DB`, 폴더 ID 1MGPlHmS-z34z61PV0eW-qqjwQjJoQclA)
- 시작할 때 `README_운영규칙.md`와 `00_디코딩목록.csv`를 읽는다.
- 필요한 프로젝트가 목록에 있고 원본 .xgwx 수정일이 `원본수정일`과 같으면, `01_디코딩/`의 `.json`(필요하면 `_래더.txt`)만 받아서 3단계(디코딩)를 건너뛴다.
- 목록에 없거나 원본이 더 새것이면 디코딩한 뒤 `_래더.txt`·`_변수.csv`·`.json`을 `01_디코딩/`에 원본 이름 그대로 올리고 목록 CSV를 갱신한다.
- `00_알람이력.csv`에 같은 알람·주소가 있으면 과거 `현장실제원인`·`조치내용`을 결과 맨 앞에 알려준다.
- 추적이 끝나면 결과를 `02_알람추적/YYYYMMDD_공정_주소_알람요약.txt`로 올리고 `00_알람이력.csv`에 한 줄 추가한다. 사용자가 실제 원인·조치를 알려주면 그 줄을 채운다.
- 커넥터는 파일 내용을 고칠 수 없으므로 CSV는 새 파일을 같은 이름으로 올리고 이전 파일은 휴지통으로 보낸다. 원본 .xgwx는 절대 수정·삭제하지 않는다.
- 이 DB 저장은 사용자가 승인한 상시 작업이므로 매번 저장 여부를 묻지 않는다.

## 1. 알람 정보 정리
- 사진이면 알람 메시지, 주소(예: `%MW5061.4`), 발생시각, 반복 이력을 읽는다. 같은 설비의 관련 알람(브레이크 MC, 스키드 등)이 이력에 있으면 함께 적어둔다.
- 라인·판넬·공정 이름을 알면 어느 프로젝트를 볼지 좁힐 수 있다. 모르면 전부 검색한다.

## 2. 프로젝트 파일 확보 (구글드라이브)
- `search_files`로 `title contains '.xgwx' and not title contains 'bkx'`를 검색한다. `_bkx0/1/2`는 백업이라 제외한다.
- 같은 설비 파일이 여러 개면 수정일이 가장 최근인 것을 쓴다. 사용자에게 파일 날짜를 알려준다. 라인에서 수정된 뒤 갱신이 안 됐으면 결과가 틀릴 수 있기 때문이다.
- `download_file_content`는 파일을 디스크(`/tmp/claude-tool-results/...bin`)에 저장한다. 그 파일을 작업 폴더 `xg/in/<이름>.xgwx`로 복사한다.
- 이미 디코딩한 JSON이 이번 세션 작업 폴더에 있으면 다시 받지 않는다.

## 3. 디코딩
아래 두 스크립트를 `xg/scripts/`에 그대로 저장한다(Write 도구 사용). 그다음 프로젝트마다 실행한다.
```
python3 -I xg/scripts/xgdecode.py xg/in/<이름>.xgwx xg/out
```
출력: `<이름>_래더.txt`(래더를 텍스트로 옮긴 것), `<이름>_변수.csv`(변수명·주소·코멘트·종류), `<이름>.json`(추적용 인덱스).

형식 메모 (역분석 결과):
- .xgwx는 "XG5000 WORKSPACE FILE" 헤더 + gzip(XML)이다.
- XML의 `ProgramData`/`Symbols`는 Base64 + BZip2로 압축돼 있다.
- 래더 요소 타입: 06=a접점, 07=b접점, 08=P펄스, 0E=코일, 10=SET, 11=RST, 3F=렁 코멘트, 46=FB 피연산자, 67=펑션블록.
- 문자열은 MFC CString(UTF-16) 형식이다.

## 4. 알람이 있는 프로젝트 찾기 → 역추적
- 먼저 CSV에서 알람명을 grep한다. 주소는 PLC마다 겹칠 수 있으므로, 주소만 일치하고 이름·코멘트가 다르면 **같은 알람이 아니다**.
- 추적 실행:
```
python3 -I xg/scripts/trace.py xg/out/<프로젝트>.json [다른.json ...] -- <알람명|주소|키워드> 3
```
- 마지막 숫자는 추적 깊이다(기본 3). 결과가 너무 길면 2로 줄이고, 끝까지 안 내려가면 4~5로 늘린다.
- 출력에서 `■`는 렁, `▶ 입력 IO`는 최종 원인 후보, `·`는 이 변수를 켜는 렁이 없는 변수다(HMI·통신·로봇 신호일 수 있음).

## 5. 매뉴얼·자료 찾기
- 추적 결과의 입력 IO 코멘트에서 설비·부품 키워드를 뽑는다(EOCR, 인버터, 라이트커튼, 실러, 모터 번호 등).
- 드라이브에서 먼저 찾는다: `01_PLC_공통매뉴얼`, `&PLC_IO`, `01_PLC` 폴더, `PLC_XGI_고급교육_요약.pdf`, 작업일지·설명서 문서. `fullText contains '<키워드>'`도 함께 쓴다.
- 찾은 PDF는 관련 페이지만 읽는다. 트립 코드 표, 리셋 방법, 배선도 같은 부분이다.
- 드라이브에 없으면 웹에서 제조사 공식 매뉴얼을 검색한다(LS ELECTRIC, 슈나이더/삼화 EOCR, 인버터 제조사 등). 출처 링크를 남긴다.

## 6. 결과 보고 (모바일에서 읽기 좋게)
1. **결론 한 줄**: "이 알람은 A 또는 B(b접점)일 때 켜지고, 리셋 전까지 자기유지됨"
2. **점검할 입력 IO 목록**: 주소, 코멘트, a/b접점 여부. b접점이면 "신호가 끊기면 알람"이라고 풀어서 쓴다.
3. **현장 점검 순서**: 가능성 높은 것부터. 반복 발생 이력이 있으면 반영한다.
4. **매뉴얼 근거**: 해당 페이지나 링크.
5. **리셋 조건**: 추적 결과에 나온 리셋 접점.
6. **한계 명시**: 오프라인 파일 분석이라 실시간 접점 상태는 모른다. 병렬 분기와 FB 핀 매칭은 근사치라 XG5000 모니터링으로 최종 확인해야 한다. 파일 날짜도 밝힌다.

원문 렁이 필요하면 `_래더.txt`에서 해당 렁을 인용한다. `PLC_래더DB`에 저장하는 것은 묻지 않고 하며, 그 밖의 곳에 저장하거나 보낼 때만 파일 이름을 먼저 물어본다.

## 7. 못 찾았을 때
- 검색한 프로젝트 목록을 밝히고, "이 HMI가 붙은 PLC 파일이 드라이브에 없다"고 분명히 말한다. 주소만 우연히 겹친 변수를 원인으로 제시하지 않는다.
- 해당 라인의 .xgwx를 드라이브에 올려달라고 요청한다.
- 그동안 쓸 수 있는 일반 점검 순서를 "일반론"이라고 표시해서 준다.

## 안전
- 이 분석은 점검 방향을 잡기 위한 참고용이다. 전기 작업은 LOTO 등 현장 안전 절차를 따르라고 짧게 덧붙인다.
- PLC 프로그램을 수정하거나 강제 출력하라고 제안하지 않는다.

---

## 스크립트 A: xgdecode.py
```python
"""LS ELECTRIC XG5000 .xgwx 디코더 (gzip XML + bzip2 래더 바이너리 -> 텍스트/CSV/JSON). 역분석 기반, 근사치 포함."""
import sys,struct,re,bz2,base64
def cstrings(d):
    i=0;res=[]
    while i<len(d)-4:
        if d[i:i+3]==b'\xff\xfe\xff':
            n=d[i+3];j=i+4
            if n==0xff: n=struct.unpack('<H',d[j:j+2])[0]; j+=2
            s=d[j:j+2*n].decode('utf-16le','replace'); res.append((i,j+2*n,s)); i=j+2*n
        else: i+=1
    return res
import xml.etree.ElementTree as ET
SYM={0x06:'NO',0x07:'NC',0x08:'P',0x0e:'COIL',0x10:'SET',0x11:'RST',0x3e:'X3E',0x3f:'CMT',0x46:'OPR',0x01:'L1',0x02:'L2'}
def rdstr(d,i):
    n=d[i+3];j=i+4
    if n==0xff: n=struct.unpack('<H',d[j:j+2])[0]; j+=2
    return d[j:j+2*n].decode('utf-16le','replace'), j+2*n
def parse(d):
    items=[]
    pat=re.compile(rb'([\xff\x00])([\x01\x02\x06\x07\x08\x0e\x10\x11\x3e\x3f\x46\x67])\x00\x00\x00(.)(..)\x00',re.S)
    for m in pat.finditer(d):
        t=m.group(2)[0]; lead=m.group(1)[0]
        if (t==0x67)!=(lead==0): continue
        c=m.group(3)[0]; r=struct.unpack('<H',m.group(4))[0]
        if r%4 or (c%3!=1 and t!=0x3f): continue
        e={'t':t,'c':c,'r':r//4,'pos':m.start()}
        k=d.find(b'\xff\xfe\xff',m.end(),m.end()+14)
        if t!=0x67:
            e['s']=rdstr(d,k)[0] if k>=0 else ''
        else:
            strs=[];j=m.end()
            while len(strs)<60:
                k=d.find(b'\xff\xfe\xff',j,j+80)
                if k<0: break
                s,j2=rdstr(d,k); strs.append((s,d[k-2] if k>=2 else 0)); j=j2
            names=[s for s,_ in strs]
            nm=names[4] if len(names)>4 else '?'
            pins=[];after=False
            for s,f in strs:
                if s==nm: after=True; continue
                if after and s and not s.startswith(('ARRAY','ANY','BOOL','INT','WORD','DINT','TIME','STRING','UINT','REAL','DWORD','BYTE','LWORD','UDINT','SINT','USINT','LREAL')) and re.fullmatch(r'[A-Z_0-9]+',s):
                    if s in('EN','ENO'): break
                    pins.append((s, bool(f&0x20)))
            e['s']=nm; e['pins']=pins
        items.append(e)
    return items

SYMS={}
def lab(s):
    c=SYMS.get(s)
    return f'{s}«{c}»' if c else s
RUNGS=[]
def render(items,prog=''):
    out=[];cmt='';cur={'prog':prog,'n':0,'cmt':'','lines':[],'cond':[],'out':[]};RUNGS.append(cur)
    fbs=[e for e in items if e['t']==0x67]
    ops=[e for e in items if e['t']==0x46]
    att={id(f):{'in':[],'out':[],'inst':None} for f in fbs}
    for o in ops:
        above=[f for f in fbs if f['c']==o['c'] and f['r']==o['r']+1]
        if above: att[id(above[0])]['inst']=o; continue
        cands=[f for f in fbs if f['r']<o['r']<=f['r']+12]
        ins=[f for f in cands if f['c']-3==o['c']]
        if ins: att[id(max(ins,key=lambda f:f['r']))]['in'].append(o); continue
        outs=[f for f in cands if f['c']<o['c']]
        if outs: att[id(max(outs,key=lambda f:(f['r'],f['c'])))]['out'].append(o); continue
        o['orphan']=1
    byrow={}
    for e in items:
        if e['t'] in(0x01,0x02,0x3e): continue
        if e['t']==0x46 and not e.get('orphan'): continue
        byrow.setdefault(e['r'],[]).append(e)
    prev=-5;n=0
    for r in sorted(byrow):
        row=sorted(byrow[r],key=lambda e:e['c'])
        if row[0]['t']==0x3f:
            for e in row:
                if e['s'].strip(): out.append(f"\n// {e['s'].strip()}"); cmt=e['s'].strip()
            prev=-5; continue
        first=row[0]['c']//3
        has_out=any(e['t'] in(0x0e,0x10,0x11,0x67) for e in row)
        if (first==0 and (r>prev+1 or (has_out and cur['out']))) or r>prev+6:
            n+=1; out.append(f'\n[렁 {n}]'); cur={'prog':prog,'n':n,'cmt':cmt,'lines':[],'cond':[],'out':[]}; RUNGS.append(cur)
        prev=r
        parts=[]
        for e in row:
            t=e['t'];s=e['s']
            if t==0x06: parts.append(f'-| {lab(s)} |-')
            elif t==0x07: parts.append(f'-|/ {lab(s)} |-')
            elif t==0x08: parts.append(f'-|P {lab(s)} |-')
            elif t==0x0e: parts.append(f'-( {lab(s)} )')
            elif t==0x10: parts.append(f'-(S {lab(s)} )')
            elif t==0x11: parts.append(f'-(R {lab(s)} )')
            elif t==0x46: parts.append(f'[{lab(s)}]')
            elif t==0x67:
                a=att[id(e)];ip=[p for p,i in e['pins'] if i];op=[p for p,i in e['pins'] if not i]
                ins=sorted(a['in'],key=lambda o:o['r']);outs=sorted(a['out'],key=lambda o:o['r'])
                ia=', '.join(f"{ip[k] if k<len(ip) else 'IN'}={lab(o['s'])}" for k,o in enumerate(ins))
                oa=', '.join(f"{op[k] if k<len(op) else 'OUT'}={lab(o['s'])}" for k,o in enumerate(outs))
                inst=f"{a['inst']['s']}:" if a['inst'] else ''
                parts.append(f'-[{inst}{s}({ia})' + (f' => {oa}]' if oa else ']'))
        ind='   ' if first==0 else '   ' + '  ┗ ' 
        out.append(f'{ind}'+'  '.join(parts)); cur['lines'].append(f'{ind}'+'  '.join(parts))
        for e in row:
            t=e['t']
            if t in(0x06,0x07,0x08): cur['cond'].append((SYM.get(t),e['s']))
            elif t in(0x0e,0x10,0x11): cur['out'].append((SYM.get(t),e['s']))
            elif t==0x67:
                a=att[id(e)]
                for o in a['in']: cur['cond'].append(('FBIN:'+e['s'],o['s']))
                for o in a['out']: cur['out'].append(('FBOUT:'+e['s'],o['s']))
    return out
def load_syms(root):
    s=list(root.iter('Symbols'))[0]
    d=bz2.decompress(base64.b64decode(s.text));cur=None;recs=[]
    for a,b,t in cstrings(d):
        if re.fullmatch(r'GL\d{1,3}',t): cur=[t];recs.append(cur)
        elif cur is not None: cur.append(t)
    return recs
if __name__=='__main__':
    # 사용법: python3 -I xgdecode.py <프로젝트.xgwx> <출력폴더>
    import os,zlib,csv,json
    src,od=sys.argv[1],sys.argv[2]; os.makedirs(od,exist_ok=True)
    stem=os.path.splitext(os.path.basename(src))[0]
    raw=open(src,'rb').read(); i=raw.find(b'\x1f\x8b\x08')
    root=ET.fromstring(zlib.decompressobj(31).decompress(raw[i:]))
    recs=load_syms(root)
    for r in recs:
        if len(r)>4: SYMS[r[1]]=(r[2]+(' '+r[4] if r[4] else '')).strip()
    with open(f'{od}/{stem}_변수.csv','w',newline='',encoding='utf-8-sig') as f:
        w=csv.writer(f); w.writerow(['변수명','주소','코멘트','종류'])
        for r in recs: w.writerow([r[1],r[2],r[4] if len(r)>4 else '',r[5] if len(r)>5 else ''])
    allout=[]
    for p in root.iter('Program'):
        pd=p.find('.//ProgramData')
        if pd is None or not pd.text: continue
        d=bz2.decompress(base64.b64decode(pd.text)); name=(p.text or '').strip()
        allout.append(f'\n\n==================== 프로그램: {name}  [{p.get("Comment","").strip()}]')
        allout+=render(parse(d),name)
    open(f'{od}/{stem}_래더.txt','w',encoding='utf-8').write('\n'.join(allout))
    json.dump({'rungs':RUNGS,'syms':{r[1]:{'addr':r[2],'cmt':r[4] if len(r)>4 else '','kind':r[5] if len(r)>5 else ''} for r in recs}},open(f'{od}/{stem}.json','w',encoding='utf-8'),ensure_ascii=False)
    print(f'{stem}: 변수 {len(recs)}개, 렁 {len(RUNGS)}개 -> {od}')
```

## 스크립트 B: trace.py
```python
"""알람 역추적기: python3 -I trace.py <index.json> [<index2.json> ...] -- <알람명|주소|키워드> [깊이]"""
import sys, json, re

def load(paths):
    rungs, syms = [], {}
    for p in paths:
        d = json.load(open(p, encoding='utf-8'))
        proj = p.rsplit('/', 1)[-1].rsplit('.', 1)[0]
        for r in d['rungs']:
            r['proj'] = proj
            rungs.append(r)
        for k, v in d['syms'].items():
            v['proj'] = proj
            syms[(proj, k)] = v
    return rungs, syms

def base(name):
    return re.sub(r'\[.*?\]', '', name or '').strip()

def find_targets(q, syms):
    ql = q.lower()
    exact = [k for k, v in syms.items() if k[1].lower() == ql or v['addr'].lower() == ql]
    if exact:
        return exact, True
    return [k for k, v in syms.items() if ql in k[1].lower() or ql in v['cmt'].lower()][:20], False

PROJ = ''
def label(n, syms):
    v = syms.get((PROJ, base(n)))
    if not v:
        return n
    extra = ' '.join(x for x in (v['addr'], v['cmt']) if x)
    return f'{n} «{extra}»' if extra else n

def drivers(name, rungs):
    b = base(name)
    return [r for r in rungs if r['proj'] == PROJ and any(base(o[1]) == b for o in r['out'])]

SKIP = {'_ON', '_OFF', '_T20MS', '_T100MS', '_T200MS', '_T1S', '_T2S', '_T10S', '_T20S', '_T60S'}

def trace(name, rungs, syms, depth, seen, inputs, out, lvl=0):
    b = base(name)
    if b in seen or b in SKIP:
        return
    seen.add(b)
    v = syms.get((PROJ, b), {})
    pad = '  ' * lvl
    if v.get('kind') == 'I' or v.get('addr', '').startswith('%I'):
        inputs[b] = v
        out.append(f'{pad}▶ 입력 IO: {label(b, syms)}')
        return
    ds = drivers(b, rungs)
    if not ds:
        out.append(f'{pad}· {label(b, syms)}  (이 변수를 켜는 렁 없음: HMI·통신·외부 입력일 수 있음)')
        return
    for r in ds[:4]:
        out.append(f"{pad}■ {label(b, syms)}  ← [{r['proj']} / {r['prog']} / 렁 {r['n']}] {r['cmt']}")
        for ln in r['lines']:
            out.append(f'{pad}   {ln.strip()}')
        if lvl >= depth:
            continue
        for kind, n in r['cond']:
            if n and not re.fullmatch(r"[-0-9.#A-Za-z]*#.*|-?\d+(\.\d+)?", n):
                trace(n, rungs, syms, depth, seen, inputs, out, lvl + 1)

if __name__ == '__main__':
    a = sys.argv[1:]
    k = a.index('--')
    paths, q = a[:k], a[k + 1]
    depth = int(a[k + 2]) if len(a) > k + 2 else 3
    rungs, syms = load(paths)
    tg, exact = find_targets(q, syms)
    if not tg:
        print(f'"{q}" 에 해당하는 변수를 어느 프로젝트에서도 못 찾음 (해당 라인 .xgwx가 없을 가능성)'); sys.exit(1)
    if len(tg) > 1:
        print('후보 변수 (프로젝트 / 이름 / 주소 / 코멘트):')
        for p, n in tg:
            v = syms[(p, n)]; print(f"  - [{p}] {n}  {v['addr']}  {v['cmt']}")
        print('※ 주소는 PLC마다 겹칠 수 있음. 알람명·코멘트가 맞는 후보를 고를 것.\n')
    for p, n in (tg[:3] if exact else tg[:1]):
        PROJ = p
        print(f'########## [{p}] {n} 추적 ##########')
        out, inputs = [], {}
        trace(n, rungs, syms, depth, set(), inputs, out)
        print('\n'.join(out))
        print('\n===== 점검할 입력 IO 요약 =====')
        for m, v in inputs.items():
            print(f"- {m}  {v.get('addr','')}  {v.get('cmt','')}")
        print()
```