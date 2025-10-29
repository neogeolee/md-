사내BIM학습
B.E.Ps 시스템 BIM Execution Plan samples
설계방식 왜곡 & 디지털전환
▢ 상용 Engineering S/W의 특성
ㅇ 일반적으로 S/W의 개발에는 개발시간뿐만 아니라 개발비, 판매비, Version
Up, 관리비 등 대규모 비용이 발생하는데 특히, 초기 투자비용이 매우 크게 발
생한다. ENG S/W의 경우 시간, 비용 이외에도 분야별 전문지식의 요구로 인
해 참여 인력의 제약이 매우 높아 일반 S/W보다 접근이 훨씬 어렵다. 이러한
이유로 현재 사용 중인 대부분의 ENG S/W들은 개발 및 판매를 시작한 지 매
우 오래된 것들이 대부분이다.
ㅇ 상용 S/W는 판매(구독)수입을 확보해야만 하므로 사용자 수를 최대한 늘려야
한다. 이를 위해서는 넓은 범위로 사용 가능한 범용적인 S/W로 개발되어야 하
고, 사용자의 이용시간을 최대한 늘려야 한다. 따라서 이러한 범용 program에
서 분야별 특성을 반영한 전문성, 효율성을 기대하기는 곤란하다. 또한, 사용자
의 예속성 강화를 위해 많은 명령어 창을 만들어 기능적 사용에 치중하게 만든
다.
ㅇ 이뿐만 아니라 시장 점유율을 높여 지배력을 발휘하고자 한다. 사용자 범위를
확대하고 기술예속을 심화시키기 위해, Main program에 기생하여 작동하는
전용 program (3rd party, add-on)의 개발을 유도하며 이를 자신들의 생태계
구축이라 부르고 있다. 실례로 Autodesk의 AutoCAD는 본연의 2D drawing
작성기능보다는 3rd party program들의 사용 제약으로 타 CAD S/W로의 사
용자 유출을 막는다.
ㅇ 이러한 대형 S/W 전문회사에 사용 및 기술적용이 종속되게 되면 지속해서 높
아지는 S/W의 사용료(구독료) 문제뿐만 아니라 자체적 엔지니어링 기술의 발
전은 불가하게 되어 기술예속은 더욱 가속화될 수밖에 없다. 기술 종속으로 인
한 피해는 단순한 비용지출 문제를 넘어 개별 기업뿐만 아니라 국내 건설산업
전반에 미치는 악영향이 너무 크게 된다. 특히 엔지니어링 사업을 하는 회사의
경우 그 존폐가 달리게 될 것이다.
※ 이 문서는 한맥가족사의 내부학습 및 지침용으로 만들어진 것이므로 대외 유출에 주의하시기 바랍니다.

사내BIM학습
B.E.Ps 시스템 BIM Execution Plan samples
ㅇ 상용 S/W는 주로 외국의 대형소프트웨어 전문회사가 범용성을 목적으로 제조
와 건축에 기반한 광범위한 기능을 탑재하여 다양한 분야에서 활용될 수 있도록
개발하였다. 따라서 인프라시설의 다양성과 비정형성 및 프로세스별로 필요한
성과물을 생성하기 위해서는 3rd party로 기능을 추가하여 사용해야 한다.
구분 상용 S/W 3rd Party 전문/전용 S/W
∘ 세계시장을 Target으로 S/W ∘ 범용 S/W내에서 엔진과 기∘ 엔진과 기능을 협업 또는 자
전문회사가 판매를 목적으 능을 이용하여 특정 목적의  체 개발하여 특정 목적의 결
로 개발된 제품 결과물을 쉽게 도출되도록  과물 생산을 위해 자신만의 
개발 방법으로 개발
개 념
∘ 차량으로 말하면 성능 좋은 덤∘ 만일 곡물 운반이 목적이라∘ 곡물 운반용 차량 자체를 만
프트럭, 버스 등을 생산하는  면, 곡물 저장용 탱크를 제작 드는 업체(곡물의 종류별로 
업체(사용자가 목적에 맞게  하고 차량에 탱크를 설치하 다양한 차량 제작 가능)
기능을 추가, 이용토록 유도) 는 업체
∘ 대형 S/W 전문회사 ∘ 업무효율 증진을 목적으로 ∘ 대규모 S/W 개발 투자 의지
하는 개인/회사 가 있는 엔지니어링 회사
개발
 - 국외: AutoDesk, Bentley,  -회사: 나모소프트, 호건코리아,  - 기술개발센터
주체
ESRI 등 KG, 서영엔지니어링
 - 국내: 마이다스아이티  -개인: DUFA, 다정다감
∘ Model제작 도구이므로 모델 ∘ 주목적이  특정  목적물의 ∘ Model제작에서 성과품 제
제작과 성과품 작성은 사용 Model 제작, 성과품 작성은  작 까지 연속해서 만들어 내
성과품
자가 알아서 수행하여야 함 별도의 Process가 필요함 는 System
∘ 세계시장  전체를  보고 ∘ 초기 단계의 개발이 쉬우므∘ 판매의 목적보다 생산성/기
Business를 수행, BIM 생태 로, 현업의 업무효율 증진을  술축적/효율성에 집중, 초기
계 자체를 독점하려는 의도 목적으로 대부분 출발 투자에 기간과 비용이 너무 
가 큼 크고 엔지니어링 능력과 S/W 
특 징 개발 능력이 모두 있어야 함
∘ 동일한 방식으로 후발주자∘ 독과점 유지와 생태계 형성∘ 목적 달성시 파괴력이 매우 크
가 경쟁하는 것은 무리, 지속 을  유도하기  위해서  범용 며, Paradigm 전환 선두 역할
적으로 S/W사용료 (유지관 S/W 판매사에서 적극 지원
리비)는 증가될 것임
※ 이 문서는 한맥가족사의 내부학습 및 지침용으로 만들어진 것이므로 대외 유출에 주의하시기 바랍니다.

사내BIM학습
B.E.Ps 시스템 BIM Execution Plan samples
▢ 분야별 S/W의 종류
분야 주요 목적 비고
∘ 지형 및 지질, 사회 인문분야 정보를 분석하여 기본 데이터 확보
조사 ∘ GIS 프로그램을 사용하여 공간 데이터를 시각화하고 분석
∘ 최근에는 Web Crawling 기술을 사용하여 데이터 축적
∘ 지형 및 구조물 해석을 통해 시설의 안전성 확보
해석 ∘ 수리해석을 통해 홍수 예측 및 대비 계획 수립 
∘ 시뮬레이션을 통해 해석결과를 시각적으로 확인
∘ 데이터의 관리와 분석을 통한 공사비 산출
단가/공정 ∘ 자원의 투입 시기와 영향 파악을 통한 공정계획
∘ 계획 및 자원 할당 최적화로 프로젝트 효율성 향상
∘ 설계 및 계획을 시각적으로 표현하여 이해와 소통
Graphic ∘ 협력 및 의사소통 도구의 기능 수행
∘ 가상현실, 증강현실을 통해 간접경험 제공
※ 이 문서는 한맥가족사의 내부학습 및 지침용으로 만들어진 것이므로 대외 유출에 주의하시기 바랍니다.

사내BIM학습
B.E.Ps 시스템 BIM Execution Plan samples
▢ 분야별 상세
가) 조사, 계획, 분석: 대부분 외산 제품(S/W)
분  야 제품명(제조사) 비  고
사회‧경제 doraap(RAAP)  PROM(InfraShift) Web Crawling
GIS ArcGIS(ESRI)  QGIS(OpenSource)  Shape handling
Pix4D(Pix4D) MetaShape(AgiSoft)
조사 측량 Terra(DJI) Li360(GUI)
ConceptStation(Bently)
지반 XSitemap(CEG)  Surfer(GoldenSoftware)
교통 EMME/2.3(INRO) u-Fosnet(RST Int‘l)
수요 Tableau(Tableau S/W) TransCAD(Caliper CORP)
계획 예측 TOVA(OpenEND)
교통분석 T-7F(McTrans) VISSIM(PTV),
도시계획 OpenCities Planner(Bently)
SoundPlan(SoundPlan) SanalystBase(씨스데브)
환    경
AERMOD(USEPA)
조    경 Landy(OnCoreS&T)
나) 해석: Midas 外 대부분 외산
분  야 제품명(제조사) 비  고
MIDAS(Midas)  SAP(CSI)
구조해석 RM(Bently) ABAQUS(ABAQUS Inc.) 1)In-House S/W
Ansys Mechanical(Ansys) 3DS(DM)  1)
GTS NX/Soilwork(Midas) Proshake(EduPro)
지반해석 GeoRock(GeoStru) FLAC2D(ITASCA)
DIPS/Swedge(Geoslope) AutoSlope(이지소프트)
말뚝해석 -Pile/L-Pile(ENSOFT) XSlope-Pile(CEG)
HEC-RAS(US Army Corps) HY-8(US DoT)
수리·수문 SWMM(US EPA) Fard2006(행안부)
TubnPro(HydroInfo) WANDA(Deltares)
OpenForm(OpenCFD) FlipFluid(Blender 3rd)
유체해석 AFT Arrow(AFT) FLOW-3D(FLOW Science)
Fluent(Fluent Inc.)
SUNEX(지오그룹ENG) Excav/w(한국지오컨설턴트)
가 시 설 
GeoXD(Midas)
※ 이 문서는 한맥가족사의 내부학습 및 지침용으로 만들어진 것이므로 대외 유출에 주의하시기 바랍니다.

사내BIM학습
B.E.Ps 시스템 BIM Execution Plan samples
다) 단가/공정: 국내
분  야 제품명(제조사) 비  고
EBS(글로텍) STmate(경영정보(주))
단    가  EST(다산소프트) EMS/FIN/RC(고려전산주)
SGS(나스) WWCE(수자원공사)
공정관리 Primavera(Oracle) MS Project(Microsoft)
라) Graphic(도면, 3D 모델): 대부분 외산
분  야 제품명(제조사) 비  고
2D 도면 AutoCAD(Autodesk)  ZWCAD(ZWCAD)
1)Open source
(CAD) CADian(InteliCAD)1)
Rhino(Rhino) SketchUp(Trimble)
Blender(OpenSource) Cinema 4D(Maxon)
3D Modeler
Revit/Civil3D/Fusion 360(Autodesk)
OpenRoads Designer/OpenBuildings Designer(Bently)
Rendering Naviswork(Autodesk) Unity(Unity)
 & Vissim(PTV AG) V-Ray(chaos)
Simulation Unreal/Twin Motion(EpicGames)
마) 분야별, 3rd party(더부살이, Add-on) S/W
ㅇ 현재 국내외 모든 Process S/W는 3rd Party로서만 개발되고 있으며, 자체
Graphic Engine과 Tool을 갖고있는 업체 없음
      숙  주  
AutoCAD Civil 3D OpenRoads Designer/기타
 분  야
단지/도시 LH-CDS(우대→LH) KG-LAND(KG)
RP(나모) KG-Road(KG) EasyRoad(서영)
도로/철도/
RD(평화DATA) AdSec(Oasys, Rhino)
하천
BIMRoad(한길)
구 조 물 ARoad/AAbutPier/ACulvert(한길)
iPipe(삼안)
상하수도 MAKESW(개인)
PipeTools(CLtech)
* BOLD(기울임) 은 국내 제작 S/W를 의미
※ 이 문서는 한맥가족사의 내부학습 및 지침용으로 만들어진 것이므로 대외 유출에 주의하시기 바랍니다.

사내BIM학습
B.E.Ps 시스템 BIM Execution Plan samples
▢ 주요 3D Modeling Editor의 검토
Revit Rhino Sketch UP Blender
구 분
(Autocad) (Robert McNeel) (Trimble) (Open_Source)
가 격 370만원 / 1년 150만원 / 영구 50만원 / 1년 무 료
작업용이성 △ ○ ◎ △
인터페이스
○ ○ ◎ △
직관성
공학모델
◎ ◎ △ ○
정밀도
곡면 등
특
○ ◎ ○ ◎
형태자유도
징
∘ BIM 객체 정보관리∘ Nurbs 기반 비정형 ∘ 직관적인  인터페∘ 게임 아이템 개발 
에 특화 모델링에 특화 이스로 사용 편의 등 비정형 모델링
성 우수 에 특화
소  결
∘ AutoCAD  사용자∘ 기하정보  기반의 ∘ 수치정보  기반의 ∘ 자체  시뮬레이션 
의 사용성 비교적  정밀도 높은 공학  공학 모델링 정밀 및 렌더링 기능 포
용이 모델링 도 낮음 함
∘ 정형화된  시설물∘ 지형‧선형‧시설물∘ 비정형  모델링을 ∘ 수치 정보에 기반
의 반복 배치 형태 간 다양성과 비정 위한 플러그인 필 한 시설물 모델링 
의 건축 기반 형 모델링에 특화 요 구현 매우 복잡(어
인프라 
되어 인프라 시설 려움)
시설물 적용성
∘ 비정형  선형기반  물 적용성 매우 높∘ 정밀도 요구가 낮∘ Add-on 및 필요기
인프라 시설물 적 음 은계획 및  Idea 검 능들의 별도 개발 
용 곤란 증에 활용 필요
Visual Scripting Visual Scripting 라이브러리 공유 Editor/Rendering
부가기능
기능(Dynamo) 기능(Grasshopper) 플랫폼 운영 기능 동시 제공
활용용도 인프라 사용 제한적 Model 수정‧보완 기획 Model 검증 렌더링, 실사화 등
※ 이 문서는 한맥가족사의 내부학습 및 지침용으로 만들어진 것이므로 대외 유출에 주의하시기 바랍니다.