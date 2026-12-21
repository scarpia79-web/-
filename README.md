# -<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>전자담배 매장 찾기</title>

<!--
  [1단계] 아래 YOUR_CLIENT_ID 를 네이버 클라우드 플랫폼에서 발급받은 Client ID로 바꾸세요.
  (따옴표나 공백은 지우지 말고, 글자만 바꿉니다)
-->
<script src="https://oapi.map.naver.com/openapi/v3/maps.js?ncpKeyId=YOUR_CLIENT_ID"></script>

<style>
  :root {
    --bg: #f6f7f4;
    --panel: #ffffff;
    --ink: #1d2a24;
    --muted: #66736c;
    --line: #dfe4df;
    --accent: #1f6f55;
  }
  * { box-sizing: border-box; }
  html, body { height: 100%; margin: 0; }
  body {
    font-family: -apple-system, "Apple SD Gothic Neo", "Malgun Gothic", "Noto Sans KR", sans-serif;
    color: var(--ink);
    background: var(--bg);
    display: flex;
    flex-direction: column;
  }
  header {
    padding: 14px 18px;
    background: var(--panel);
    border-bottom: 1px solid var(--line);
  }
  header h1 { font-size: 18px; margin: 0 0 4px; }
  header p { margin: 0; font-size: 13px; color: var(--muted); }
  main { flex: 1; display: flex; min-height: 0; }
  aside {
    width: 320px;
    background: var(--panel);
    border-right: 1px solid var(--line);
    display: flex;
    flex-direction: column;
    min-height: 0;
  }
  .search { padding: 12px; border-bottom: 1px solid var(--line); }
  .search input {
    width: 100%;
    padding: 10px 12px;
    font-size: 15px;
    border: 1px solid var(--line);
    border-radius: 6px;
  }
  .search input:focus-visible { outline: 2px solid var(--accent); outline-offset: 1px; }
  #list { list-style: none; margin: 0; padding: 0; overflow-y: auto; flex: 1; }
  #list li {
    padding: 12px 14px;
    border-bottom: 1px solid var(--line);
    cursor: pointer;
  }
  #list li:hover, #list li:focus-visible { background: #eef4f0; outline: none; }
  #list .name { font-weight: 600; font-size: 15px; }
  #list .meta { font-size: 13px; color: var(--muted); margin-top: 3px; line-height: 1.5; }
  #list .empty { padding: 16px; color: var(--muted); font-size: 14px; cursor: default; }
  #map { flex: 1; min-width: 0; }
  .info { padding: 10px 12px; font-size: 13px; line-height: 1.6; min-width: 190px; }
  .info strong { font-size: 14px; }
  .info a { color: var(--accent); }
  @media (max-width: 720px) {
    main { flex-direction: column-reverse; }
    aside { width: 100%; height: 40%; border-right: none; border-top: 1px solid var(--line); }
    #map { height: 60%; flex: none; }
  }
</style>
</head>

<body>
<header>
  <h1>전자담배 매장 찾기</h1>
  <p>성인만 이용할 수 있는 서비스입니다.</p>
</header>

<main>
  <aside>
    <div class="search">
      <input id="q" type="search" placeholder="매장 이름이나 주소로 검색" aria-label="매장 검색">
    </div>
    <ul id="list"></ul>
  </aside>
  <div id="map"></div>
</main>

<script>
  /*
    [2단계] 매장 목록입니다. 지금 들어있는 3곳은 연습용 가짜 정보예요.
    실제 매장 정보로 바꾸려면 { } 한 덩어리를 복사해서 이어 붙이고 내용을 고치세요.
    - lat(위도), lng(경도)는 네이버 지도에서 매장을 우클릭하면 확인할 수 있어요.
    - 각 덩어리 끝에는 쉼표(,)를 꼭 붙이세요.
  */
  var stores = [
    { name: "예시 매장 A", address: "서울 중구 세종대로 110", phone: "02-000-0001", hours: "10:00 ~ 22:00", lat: 37.5663, lng: 126.9779 },
    { name: "예시 매장 B", address: "서울 종로구 종로 1", phone: "02-000-0002", hours: "11:00 ~ 21:00", lat: 37.5704, lng: 126.9831 },
    { name: "예시 매장 C", address: "서울 마포구 양화로 160", phone: "02-000-0003", hours: "12:00 ~ 23:00", lat: 37.5563, lng: 126.9236 }
  ];

  var map = new naver.maps.Map("map", {
    center: new naver.maps.LatLng(37.5665, 126.9780),
    zoom: 12
  });

  var infoWindow = new naver.maps.InfoWindow({ anchorSkew: true });
  var markers = [];

  function infoHtml(s) {
    return '<div class="info"><strong>' + s.name + '</strong><br>' +
      s.address + '<br>' +
      '영업시간 ' + s.hours + '<br>' +
      '<a href="tel:' + s.phone + '">' + s.phone + '</a></div>';
  }

  function openInfo(i) {
    infoWindow.setContent(infoHtml(stores[i]));
    infoWindow.open(map, markers[i]);
  }

  // 지도에 마커 찍기
  stores.forEach(function (s, i) {
    var marker = new naver.maps.Marker({
      position: new naver.maps.LatLng(s.lat, s.lng),
      map: map,
      title: s.name
    });
    naver.maps.Event.addListener(marker, "click", function () { openInfo(i); });
    markers.push(marker);
  });

  // 왼쪽 목록 그리기 + 검색
  var listEl = document.getElementById("list");
  var inputEl = document.getElementById("q");

  function render() {
    var keyword = inputEl.value.trim();
    listEl.innerHTML = "";
    var shown = 0;

    stores.forEach(function (s, i) {
      var match = (s.name + " " + s.address).indexOf(keyword) !== -1;
      markers[i].setMap(match ? map : null);
      if (!match) return;
      shown++;

      var li = document.createElement("li");
      li.tabIndex = 0;
      li.innerHTML = '<div class="name">' + s.name + '</div>' +
        '<div class="meta">' + s.address + '<br>' + s.phone + '</div>';
      function go() {
        map.setCenter(markers[i].getPosition());
        map.setZoom(15);
        openInfo(i);
      }
      li.addEventListener("click", go);
      li.addEventListener("keydown", function (e) { if (e.key === "Enter") go(); });
      listEl.appendChild(li);
    });

    if (shown === 0) {
      listEl.innerHTML = '<li class="empty">검색 결과가 없어요. 다른 이름이나 주소로 찾아보세요.</li>';
    }
  }

  inputEl.addEventListener("input", render);
  render();
</script>
</body>
</html>
