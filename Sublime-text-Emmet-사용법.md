## HTML 문서 기본형 축약코드
* doc : HTML5 문서 기본 골격 [DTD 제외]
* doc4 : HTML4 문서 기본 골격 [DTD 제외]
* html:4t : HTML4 문서 관용모드 기본 골격
* html:4s : HTML4 문서 엄격모드 기본 골격
* html:xt : XHTML1 문서 관용모드 기본 골격
* html:xs : XHTML1 문서 엄격모드 기본 골격
* html:5 또는 ! : HTML5 문서 기본 골격

## 또 다른 HTML 문서 기본형 축약코드
* !!!4t : HTML4 관용모드 DTD
* !!!4s : HTML4 엄격모드 DTD
* !!!xt : XHTML1 관용모드 DTD
* !!!xs : XHTML1 엄격모드 DTD
* !!! : HTML5 DTD

## HTML 에서 Emmet 활용
* div>h3+(ul>li>a)+(dl>dt+dd) 그룹핑
* div>h3+ul>li>a^^dl>dt+dd 캐럿기호를 사용한 부모요소 접근
* p[class="a b”] or p.a.b 
* input:text
* #page>#nav>ul>li[class="item-$$"]*5   
$$    // 01 ~     
$$@-    // 5부터 거꾸로~    
$$@5    // 5부터 시작해서 증가    
$$@-5"]*5    // 5부터 시작하여 거꾸러~    
* #page>#nav>ul>li[class="item-$$@5"]{목록아이팀}*5    
{}    // 태그 내부 내용 입력
* a>{click}+strong{me!}
* p>a{clcik}+{이것은 emmet입니다~}
* p*2>lorem4
* p>lorem4.text*2

## Emmet CSS Style
















