# About UpdateEra

**UpdateEra**는 `.simplesrs`, `.srs` 확장자 양식의 텍스트를 활용해 **Emuera** 기반 게임의 번역을 저장하여 원본 버전이 올라갔을 때 번역되었던 부분을 같이 올릴 수 있게 해 주는 툴입니다. 다른 용도로도 사용이 가능한 것 같지만 저는 그 기능을 알지 못합니다.  
해당 프로그램에 대해 더 알고 싶으신 분은 [공개 아카이브용 저장소](https://github.com/SecretU4/UpdateEra)에서 해당 프로그램의 코드를 확인하실 수 있습니다.

## srs란

UpdateEra를 돌리는 데 필요한 파일 양식으로, 사용자 사전과 그 의미가 유사합니다.  
srs 양식의 예시:  

```basic
    [-TRIM-][-SORT-] # 기초 설정
    pineapple # 원문
    파인애플 # 번역문
    apple
    사과
    ;PPAP # 줄 하나만 있으므로 적용되지 않음
    pen
    펜
```

srs를 만들어 두면, 추후 emuera 기반 게임의 통합본의 버전을 올리는 경우나 패치를 추가하는 경우 등 다양한 상황에서 csv 변수 관련 미번역 구간을 찾아서 번역하거나 멀쩡하게 번역된 문장을 다시 번역해야 하는 상황 등을 예방할 수 있습니다.  
지금까지의 조사 결과, srs 양식을 사용할 수 있는 확장자에는 `.srs`, `.simplesrs`, `.richain` 이 있는 것으로 추정됩니다.

### srs의 맨 첫줄 구분자

updateera에서 srs를 인식할 때, [-영단어-]에 쓰여진 조건을 바탕으로 아래의 리스트를 재정렬해 사용하게 됩니다.

#### 구분자 목록

* `[-TRIM-]`  
  목록의 단어들의 앞뒤공백을 제거합니다.
* `[-SORT-]`  
  목록을 길이순으로 재정렬해 짧은 단어가 먼저 치환되어 긴 문장을 치환할 수 없게 되는 문제를 예방합니다. `[-REGEX-]`와 같이 사용할 수 없습니다.
* `[-WORDWRAP-]`  
  정확하게 같은 어절이 아니면 치환하지 않습니다. 이름 등을 치환할 때 유용합니다.
* `[-REGEX-]`  
  목록을 정규식으로 보고 이를 바탕으로 치환합니다. `[-SORT-]`와 같이 사용할 수 없습니다.

## UpdateEra의 사용

`.conf` 확장자 파일을 run.cmd에 드래그하여 사용합니다. 해당 파일의 설정 변수를 바꿔 사용할 수 있습니다.

* base_without_simplesrs.conf
* base.conf
* simplesrs.conf

### 설정 변수

1. 디렉토리 선택 관련
    * OO_Directory  
    기본값은 `"old_original"` 또는 `"bin\\empty"`
    * OT_Directory  
    기본값은 `"old_translated"` 또는 `"bin\\empty"`
    * NO_Directory  
    기본값은 `"new_original"` 또는 `"simplesrs_source"`
    * NT_Directory  
    기본값은 `"new_translated"`
2. 인코딩 선택 관련
    * OO_Encoding  
    기본값은 `"mskanji"`
    * OT_Encoding  
    기본값은 `"mskanji"`
    * NO_Encoding  
    기본값은 `"mskanji"`
    * NT_Encoding  
    기본값은 `"utf_16"`
3. 자동탐지 옵션 관련
    * OO_Autodetect  
    기본값은 `"safedetect"`
    * OT_Autodetect  
    기본값은 `"safedetect"`
    * NO_Autodetect  
    기본값은 `"safedetect"`
    * NT_Autodetect  
    기본값은 `"safedetect"`
4. SRS 파일 선택 관련
    * RI_File
    사용할 SRS 파일명. Era.RIChain을 통해 여러 파일을 한 번에 적용할 수 있음.
    * RI_Encoding
    사용할 SRS 파일의 인코딩. 기본값 `"utf-8-sig"`
    * RI_AutoDetect
    기본값 `"safedetect"`
5. Case_Out
    * Case1_Out
    * Case2_Out
    * Case3_Out
    * Case4_Out
    * Case5_Out
    * Case6_Out
    * Case7_Out
    * Failed_Out
6. Case_RI
    * Case1_RI
    * Case2_RI
    * Case3_RI
    * Case4_RI
    * Case5_RI
    * Case6_RI
    * Case7_RI
7. Case Action
    * Case1_Action
    * Case2_Action
    * Case3_Action
    * Case4_Action
    * Case5_Action
    * Case6_Action
    * Case7_Action
8. Report 파일
    * Report_file
9. Trim 설정
    * Trim_Prefix
