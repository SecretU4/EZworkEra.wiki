# **ERB 관련 툴 목록**

## 사용된 CSV 변수 추출

실행시 `csv 변수 명칭 사전` 기능을 이용하거나 동봉된 `CSVfnclist.csv`를 참조해 CSV 변수목록을 불러온 후, 선택한 폴더의 모든 erb 내에서 해당 변수목록에 해당하는 것들을 검색해 그 결과물을 ERB 파일별로  출력 가능한 `InfoDict`형 자료로 저장합니다.  
검색하려는 erb 파일이 많을수록 시간이 오래 소모됩니다.

## 구상 추출

선택한 폴더 내의 모든 erb 내에서 `PRINT`, `DATAFORM`으로 된 모든 줄을 검색해 그 결과물을 ERB 파일별로 출력 가능한 `InfoDict`형 자료로 저장합니다.  

## 들여쓰기 교정

선택한 폴더 내의 erb를 크롤링해 구조화한 뒤 IF 구문과 CASE 구문, DATALIST 구문을 바탕으로 들여쓰기를 교정해 출력합니다. 해당 과정에서 외부 파일로 크롤링한 erb 파일의 처리결과를 파이썬 자료형으로 sav 폴더에 저장할 수 있습니다.

* 자료 결과물 원문 예시: sample.ERB  

```basic
IF LOCAL
IF TARGET:ARG:1
PRINTFORMW 테스트입니다.
ELSE PRINTFORML TEST입니다.
ENDIF
ENDIF
```

* 자료 결과물 `InfoDict`자료형 예시: data.sav  

```python
{sample.ERB:
    [
        [0,0,0,'IF LOCAL'],
        [1,0,0,'IF TARGET:ARG:1'],
        [2,0,0,'PRINTFORMW 테스트입니다'],
        [1,0,0,'ELSE'],
        [2,0,0,'TEST입니다'],
        [1,0,0,'ENDIF'],
        [0,0,0,'ENDIF']
    ]
}
```

자료 결과물 예시: ResultFiles/sample.ERB  

```basic
IF LOCAL  
    IF TARGET:ARG:1  
    PRINTFORMW 테스트입니다.  
    ELSE  
    PRINTFORML TEST입니다.  
    ENDIF  
ENDIF
```

## [구상 변역기(변환기)](https://github.com/SecretU4/EZworkEra/wiki/_TXT_translator)

에라가 설치되어있는 폴더에서 CSV 변수를 추출하거나 이미 추출된 변수 자료를 입력받은 후, 두 번째로 선택한 폴더에서 txt 파일을 찾아 정해진 양식(문법)에 맞춰 ERB 양식으로 수정하는 툴입니다.  
자세한 내용은 링크를 참고하세요. 현재 특정한 문법이 확정되지 않아 사실상 이용할 수 없으며, 추후 기능이 삭제/변경 될 수 있습니다.

## ERB 내 CSV 인덱스 변환

`csv 변수 출력`의 결과물이나 구동 중 분석을 통해 csv 데이터를 만든 후 해당 데이터를 바탕으로 선택한 폴더 내의 모든 erb 내에서 숫자/변수명으로 된 csv 변수를 변수명/숫자로 변환해 `InfoDict`형 자료로 저장하는 기능입니다. csv 데이터가 올바르지 않은 경우 정상적인 작동을 보장할 수 없습니다.  

작동 원본 CSV 예시: FLAG.csv  

```csv
1,사과  
2,바나나;노랗거나 초록색이거나  
3,빨강
```

작동 원본 ERB 예시: Origin.erb  

```basic
IF FLAG:사과 == 1:  
PRINT 빨간 사과  
ELSEIF FLAG:2 == 0:  
PRINT 노란 바나나
```

작동 결과 예시 - 변수를 숫자로: Trans.erb  

```basic
IF FLAG:1 == 1:  
PRINT 빨간 사과  
ELSEIF FLAG:2 == 0:  
PRINT 노란 바나나
```

이와같이 변수로 호출하는 부분만을 일괄 변환합니다.
