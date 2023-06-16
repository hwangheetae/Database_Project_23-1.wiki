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

```javascript
  const [Mystate, setMyState] = useState({
    center: {
      lat: 33.450701,
      lng: 126.570667,
    },
    errMsg: null,
    isLoading: true,
  });
```
</details>

<details>
<summary>GeoLocation</summary>

```javascript
  useEffect(() => {
    //find my position with GeoLocation
    if (navigator.geolocation) {
      navigator.geolocation.getCurrentPosition(
        (position) => {
          setMyState((prev) => ({
            ...prev,
            center: {
              lat: position.coords.latitude, // 위도
              lng: position.coords.longitude, // 경도
            },
            isLoading: false,
          }));
        },
        (err) => {
          setMyState((prev) => ({
            ...prev,
            errMsg: err.message,
            isLoading: false,
          }));
        }
      );
    } else {
      // HTML5의 GeoLocation을 사용할 수 없을때 마커 표시 위치와 인포윈도우 내용을 설정합니다
      setMyState((prev) => ({
        ...prev,
        errMsg: "geolocation을 사용할수 없어요..",
        isLoading: false,
      }));
    }
  }, []);

```
</details>