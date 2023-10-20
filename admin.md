[📌 구현 내용](https://github.com/gimdaeyeon/Happy_pets_day/wiki/%EC%82%B0%EC%B1%85-%EA%B2%8C%EC%8B%9C%ED%8C%90-%EB%A6%AC%EC%8A%A4%ED%8A%B8#-%EA%B5%AC%ED%98%84-%EB%82%B4%EC%9A%A9)
[• 리스트 가져오기, 페이징, 검색 모두 비동기 처리](https://github.com/gimdaeyeon/Happy_pets_day/wiki/%EC%82%B0%EC%B1%85-%EA%B2%8C%EC%8B%9C%ED%8C%90-%EB%A6%AC%EC%8A%A4%ED%8A%B8#-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0-%ED%8E%98%EC%9D%B4%EC%A7%95-%EA%B2%80%EC%83%89-%EB%AA%A8%EB%91%90-%EB%B9%84%EB%8F%99%EA%B8%B0-%EC%B2%98%EB%A6%AC)
[• 검색기능 : 아이디, 지역(모임장소의 행정주소), 게시글 제목 3가지로 검색](https://github.com/gimdaeyeon/Happy_pets_day/wiki/%EC%82%B0%EC%B1%85-%EA%B2%8C%EC%8B%9C%ED%8C%90-%EB%A6%AC%EC%8A%A4%ED%8A%B8#-%EA%B2%80%EC%83%89%EA%B8%B0%EB%8A%A5--%EC%95%84%EC%9D%B4%EB%94%94-%EC%A7%80%EC%97%AD%EB%AA%A8%EC%9E%84%EC%9E%A5%EC%86%8C%EC%9D%98-%ED%96%89%EC%A0%95%EC%A3%BC%EC%86%8C-%EA%B2%8C%EC%8B%9C%EA%B8%80-%EC%A0%9C%EB%AA%A9-3%EA%B0%80%EC%A7%80%EB%A1%9C-%EA%B2%80%EC%83%89)
검색부분 구현은 사실 프로젝트가 마무리 되기 1주일 전에 구현했다. 퍼블리싱 할 때 까먹고 Ui를 만들어놓지 않아서 구현을 안해놨다가 검토를 하면서 만들게 되었다.

동적쿼리를 사용해보고 싶어서 검색한 결과페이징과 전체 게시글 페이징을 한 개의 쿼리로 만들었고 키워드가 있을 키워드와 검색조건에 맞는 결과를 가져오고 키워드가 없을 때에는 전체 게시글에서 가져오도록 구현했다.

[관련 코드](https://github.com/gimdaeyeon/Happy_pets_day/wiki/%EC%82%B0%EC%B1%85-%EA%B2%8C%EC%8B%9C%ED%8C%90-%EB%A6%AC%EC%8A%A4%ED%8A%B8#%EA%B4%80%EB%A0%A8-%EC%BD%94%EB%93%9C)
StrollBoardMapper.xml[ 코드로 이동](https://github.com/gimdaeyeon/happy_pets_day/blob/main/src/main/resources/mapper/StrollBoardMapper.xml)
StrollBoardService.java[ 코드로 이동](https://github.com/gimdaeyeon/happy_pets_day/blob/main/src/main/java/com/example/happypetsday/service/stroll/StrollService.java)
PaveVo.java[ 코드로 이동](https://github.com/gimdaeyeon/happy_pets_day/blob/main/src/main/java/com/example/happypetsday/vo/PageVo.java)
strollBoarList.js[ 코드로 이동](https://github.com/gimdaeyeon/happy_pets_day/blob/main/src/main/resources/static/js/strollBoard/strollBoardList.js)
산책게시판리스트