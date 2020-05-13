1. 관리자 로그인 :http://localhost/wordpressTester/wp-login.php<br>

사이트 초기설정때 아이디와 패스를 적고 로그인<br>

나는 야사시이 하니까<br>
아까 아이디랑 패스도 적어줌<br>
--------------------------
* 사용자명	: admin
* 암호: admin00
--------------------------

2.http://localhost/wordpressTester/wp-admin/<br>

관리자 페이지로 넘어감 <br>
왼쪽 상단 사이트 이름이였던 MOONTester이가 보일거임 거기를 누르면 유저 페이지가 보임<br>
다시 누르면 관리자 페이지로 다시돌아옴. <br>

http://localhost/wordpressTester/<br>
실제 유저가 보는 라이브 환경<br>

> 질문<br>
> 어드민 사이트와 유저 사이트의 변환시<br>
> "가끔 예약되어 있는 유지 보수를 위해 잠시 사용할 수 없습니다. 잠시 후에 다시 확인해 주세요."<br>
> 라는 문구가 나올때가 있습니다. 초기 셋팅 직후의 타이밍이였기 때문에 데이터의 CRUD의 가능성은 없다고 생각합니다.<br>
> 이럴경우 로그데이터는 나오는지 어느 파일에 출력되는지?<br>
> ==>아닙니다 ㅋㅋ 이건 초기상태를 깃트로 일단 저장해놓고 에러 이후 diff를 하면 되겠군여;;;;<br>
> 라이브에서도 이런 경우 자연스런 현상으로 신경쓰지 않아도 되는 지 궁금합니다.<br>


-----------------------++++++++++++-----------------------------<br>
초기 상태에서 확인하고 싶었던 것들을 확인함<br>

1.데이터 베이스 상태(나는 마리아 디비 사용중 )<br>
**워드프레스 레퍼런스를 봤다.. 워드프레스 버전마다 테이블 ER이 조금씩 다르다 <br>
현재 사용 워드 프레스는 wordpress-5.4.1임으로 이에 맞춘 테이블이 제공된다.<br>
[워드프레스 오늘 확인한 데이터 공문](https://codex.wordpress.org/ko:%ED%95%9C%EA%B5%AD%EC%96%B4)<br>
설명은 공문을 찾아서 봐달라..

wordpresstester ->데이터 베이스 이름 (초기 설정은 내가 했다.)<br>

이하,데이터베이스 초기 목록<br>
이하 참고할 것. 공문을 확인하자.<br>
https://codex.wordpress.org/ko:%ED%95%9C%EA%B5%AD%EC%96%B4<br>

 | 데이터 베이스 이름 | 행 | 종류 | 데이터정렬방식 | 크기 | <br>
 ---|:---:|---:---|:---:<br>
 | wp_commentmeta | 0 | InnoDB | utf8mb4_unicode_ci | 48.0 KB | <br>
 | wp_comments | 1 | InnoDB | utf8mb4_unicode_ci | 96.0 KB | <br>
 | wp_links | 0 | InnoDB | utf8mb4_unicode_ci | 32.0 KB | <br>
 | wp_options | 137 | InnoDB | utf8mb4_unicode_ci | 224.0 KB | <br>
 | wp_postmeta | 2 | InnoDB | utf8mb4_unicode_ci | 48.0 KB | <br>
 | wp_posts | 4 | InnoDB | utf8mb4_unicode_ci | 80.0 KB | <br>
 | wp_termmeta | 0 | InnoDB | utf8mb4_unicode_ci | 48.0 KB | <br>
 | wp_terms | 1 | InnoDB | utf8mb4_unicode_ci | 48.0 KB | <br>
 | wp_term_relationships | 1 | InnoDB | utf8mb4_unicode_ci | 32.0 KB | <br>
 | wp_term_taxonomy | 1 | InnoDB | utf8mb4_unicode_ci | 48.0 KB | <br>
 | wp_usermeta | 17 | InnoDB | utf8mb4_unicode_ci | 48.0 KB | <br>
 | wp_users | 1 | InnoDB | utf8mb4_unicode_ci | 48.0 KB | <br>

-----------------------++++++++++++-----------------------------<br>



