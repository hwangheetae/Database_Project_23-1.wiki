# map.jsx

### :world_map: 지도
- 카카오맵 API를 이용하여 화면에 지도를 표시
- geolocation API를 이용하여 자신의 현재 위치를 구하기
- 헬스장 위치 찾기 버튼을 누르면
    
    1.DB에서 헬스장의 경도와 위도를 호출한 후, 현재 위치 기준 1km 이내의 헬스장의 위치를 지도위에 마커로 표시
    2.Modal component 호출

### :computer: code
<details>
<summary>지도표시</summary>
`const DBtest = () => {
  const [data, setData] = useState([]);
  const [show, setShow] = useState(false);

  const [Mystate, setMyState] = useState({
    center: {
      lat: 33.450701,
      lng: 126.570667,
    },
    errMsg: null,
    isLoading: true,
  });`
</details>