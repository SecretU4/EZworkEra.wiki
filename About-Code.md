# EZworkEra의 코드 정보

개발하면서 특정 기능에 사용된 자료형, 클래스 역할 등을 기술합니다. 현재 수정중이기에 최신 버전의 기능과 대응하지 않을 수 있습니다.

## 사용된 모듈 및 클래스

* main.py  
    사용된 클래스는 없으며, 코드가 돌아가는 메인 소스코드. 허브의 역할을 한다고 볼 수 있음. 추가적으로 main 내부에서 사용되는 util의 Menu 클래스의 구현하기 힘든 메뉴 선택지 선택 후처리 기능도 담당함.
* util.py  
    여러 모듈에서 사용될만한 기능을 죄다 집어넣은 잡동사니 소스코드. 모든 소스코드가 여기에 일부 또는 전체가 종속되어있음.
* usefile.py  
* customdb.py  
    EZworkEra 내에서 사용하는 특정 자료형의 클래스를 다루는 모듈.
    1. InfoDict
    2. MetaInfoERB
* Ctrltool/
    1. csvcore.py  
    csv를 처리하기 위한 모듈. csv 읽기 기능과 읽기 기능을 활용한 코드 블럭이 위치해 있음.
        * CSVLoad
        * CSVFunc
    2. erbcore.py  
    erb를 처리하기 위한 모듈. erb 읽기/쓰기(미실장) 기능과 이들을 활용한 코드 블럭, 그리고 erb 메타리스트 자료형 클래스가 있음.
        * ERBLoad
        * ERBFunc
    3. erhcore.py  
    4. result.py  
    util 모듈의 shall_save_data 함수를 이용해 `sav` 에 저장된 바이너리형 자료형을 txt, erb, srs형으로 변환시키기 위한 모듈.
* System/
    1. interface.py  
    2. xmlhandling.py  
* Standalone 관련 모듈
    1. [convert_helper.py](https://github.com/SecretU4/EZworkEra/wiki/convert_helper)  
        이미지 파일 포맷 변환, 텍스트 기반 파일 인코딩 변환, 텍스트 기반 파일 내 이미지 확장자 부분 일괄변환 기능을 구현한 모듈. GUI와 Thread를 지원함.
    2. simple_util.py  
        Standalone - 모듈에서 사용하는 클래스 중 중복되지만 본판에 들어가기에는 애매한 유틸리티 집합
    3. krjp_simple_converter.py  
        현재 개발중인 모듈. 한국어 구상 <-> 일본어 구상을 원활하게 해주는 기능 탑재 예정

## 파일 처리 구조

EZworkEra의 파일 처리 구조는 대략적으로 다음과 같습니다.

1. `usefile.py\\CustomInput` 클래스를 활용해 대상 디랙토리와 인코딩 입력받음
2. `usefile.py\\LoadFile` 또는 해당 클래스의 자식 클래스를 활용해 파일을 불러옴
3. `Ctrltool` 디랙토리 내 `000Core.py` 모듈 내 클래스를 통해 파일 처리
4. `customdb.py` 내 `InfoDict` 또는 `ERBMetaInfo` 자료형 클래스를 통해 결과물 저장. 이때 결과물의 save 처리는 `usefile\\MenuPreset` 클래스의 `shall_save_data` 함수와 `load_saved_data` 함수에서 담당
5. `Ctrltool\\result.py` 모듈을 통해 4.의 결과물 출력
