# About convert_helper

본 문서는 *EZworkEra*의 스탠드얼론 실행파일인 `convert_helper.exe`와 해당 코드를 이루는 모듈 `convert_helper.py`에 대해 기술한 문서입니다.

## 기능

*convert_helper*는 하기한 기능을 가지고 있습니다. 해당 기능들은 불러온 디렉토리 및 하위 디렉토리에 모두 적용됩니다.

1. 텍스트 기반 파일 인코딩 변환  
    ERB, CSV, ERH의 파일 인코딩을 변환합니다. ver 1.0 현재 `UTF-8 with BOM`, `CP932`(SHIFT-JIS), `CP949`(EUC-KR 확장) 인코딩을 지원합니다. 이 중 `CP949`는 윈도우용 한글 인코딩으로, 인코딩 오류 예방용으로 있는 것이라 eramaker 기반 엔진에서는 호환되지 않으니 유의 바랍니다.
2. 이미지 파일 포맷 변환  
    from 에서 선택한 이미지 포맷 파일을 to 에서 선택한 이미지 포맷 파일로 바꿔줍니다. 단순히 확장자만 바꾸는 것이 아니라 실제 파일의 포맷을 변경해 정상적인 작동을 보장합니다. `WebP`, `PNG`, `JPEG(JPG)`, `GIF`를 지원하지만 동적 이미지를 지원하지 않기에 이를 변환하고자 할 경우 오류가 발생할 수 있습니다.  
    변환 가능한 포맷 중 eramaker 기반 엔진에서는 지원하지 않는 포맷이 있을 수 있습니다.
3. 텍스트 기반 파일 이미지 파일 관련 정보 변경  
    `Option`의 `Change image ext in CSV/ERB` 체크박스를 선택해 작동할 수 있습니다. ERB, CSV, ERH 파일의 텍스트 내용 중 `Convert image from` 에서 선택한 포맷 확장자를 가진 모든 텍스트를 `Convert image to`의 포맷 확장자로 변경합니다. 이미지 파일 포맷 변환 기능을 끄고 구동할 경우 디폴트값은 WebP를 PNG로 변경하는 것입니다.

## 사용된 모듈(라이브러리 및 클래스)

1. PyQt5 - GUI를 지원하는 라이브러리입니다. 용량 증가의 주범입니다.
    * QThread - 멀티스레드 지원 라이브러리입니다. GUI의 상태바 등의 정상 작동을 위해 사용되었습니다.
    * QtWidget - 창과 전체적인 레이아웃을 만드는데 사용된 라이브러리입니다.
    * 이외에도 Layout 관련 모듈과 RadioBox 관련 모듈, CheckBox 관련 모듈 등이 사용되었습니다.
2. PIL(pillow) - 이미지 처리 관련 라이브러리입니다. 이미지 파일의 포맷 변환을 위해 사용되었습니다.
3. chardet - 인코딩 에러시 해당 파일의 인코딩을 검사하기 위해 사용된 라이브러리입니다.
4. debugpy - 멀티스레드의 디버그 검사를 위한 라이브러리로 사용되었습니다.
5. EZworkEra 내부 모듈
    * simple_util - 스탠드얼론용 유틸리티 모듈입니다. 파일 목록을 불러오기 위해 사용되었습니다.
6. 파이썬 내부 라이브러리
    * os
    * sys
7. 모듈 내 클래스 목록
    * ImageConvert - 이미지 파일 처리 관련 클래스
    * TXTConverter - 텍스트 기반 파일 처리 관련 클래스
    * MainWidget - 메인 GUI 레이아웃 구성 클래스
    * RaidoBox - QRaidoButton 기반 위젯 클래스
    * MainWindow - 메인 GUI의 창 구성 클래스
    * MyThread - QThread 기반 멀티스레드 구현 클래스
