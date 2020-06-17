# **ERB 관련 툴 목록**

## 사용된 CSV 변수 추출

동봉된 CSVfnclist.csv를 참조해 해당 함수명을 불러온 후, 선택한 폴더의 모든 erb 내 해당 함수명이 있는 부분을 검색한 뒤 어떤 csv 파일  이 사용되었는지를 출력합니다. v3.3.0 현재 의미 없는 기능이라 추후 삭제될 예정입니다.
추가로 검색하려는 erb 파일이 많을수록 시간이 오래 소모됩니다.

## 구상 추출

선택한 폴더 내의 모든 erb를 검색하며 PRINT, DATAFORM 계열, 즉 인게임상에서 출력되는 텍스트만을 출력합니다.

## 들여쓰기 교정

선택한 폴더 내의 erb를 크롤링해 구조화한 뒤 IF 구문과 CASE 구문, DATALIST 구문을 바탕으로 들여쓰기를 교정해 출력합니다. 해당 과정에서 외부 파일로 크롤링한 erb 파일의 처리결과를 파이썬 자료형으로 sav 폴더에 저장할 수 있습니다.

* 자료 결과물 원문 예시:  

```basic
IF LOCAL
IF TARGET:ARG:1
PRINTFORMW 테스트입니다.
ELSE PRINTFORML TEST입니다.
ENDIF
ENDIF
```

* 자료 결과물 자료형 예시:  

```python
[[0,0,0,'IF LOCAL'],[1,0,0,'IF TARGET:ARG:1'],[2,0,0,'PRINTFORMW 테스트입니다'],[1,0,0,'ELSE'][2,0,0,'TEST입니다'],[1,0,0,'ENDIF'],[0,0,0,'ENDIF']
```

## [구상 변역기(변환기)](https://github.com/SecretU4/EZworkEra/wiki/_TXT_translator)

에라가 설치되어있는 폴더에서 CSV 변수를 추출하거나 이미 추출된 변수 자료를 입력받은 후, 두 번째로 선택한 폴더에서 txt 파일을 찾아 정해진 양식(문법)에 맞춰 ERB 양식으로 수정하는 툴입니다. 자세한 내용은 링크를 참고하세요.
