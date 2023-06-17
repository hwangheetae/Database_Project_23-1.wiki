# map.jsx

### :world_map: 지도
- 카카오맵 API를 이용하여 화면에 지도를 표시
- geolocation API를 이용하여 자신의 현재 위치를 구하기
- 헬스장 위치 찾기 버튼을 누르면
    
    1. DB에서 헬스장의 경도와 위도를 호출한 후, 현재 위치 기준 1km 이내의 헬스장의 위치를 지도위에 마커로 표시
    2. Modal component 호출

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

<details>
<summary>데이터 불러오기</summary>

```javascript
  const fetchData = () => {
    firestore.collection('health').get().then((snapshot) => {
      const dataArray = [];

      snapshot.forEach((doc) => {
        const documentId = doc.id;
        const lat = doc.data().위도;
        const lon = doc.data().경도;
        const distance = getDistanceFromLatLonInKm(lat, lon, Mystate.center.lat, Mystate.center.lng);

        if (distance < 1) {
          dataArray.push({ id: documentId, lat, lon, distance });
        }
      });

      setData(dataArray);
    });
  };
```
</details>

<details>
<summary>경도 위도로 거리구하기</summary>

```javascript
const getDistanceFromLatLonInKm = (lat1, lng1, lat2, lng2) => {
  const deg2rad = (deg) => {
    return deg * (Math.PI / 180);
  }

  var R = 6371; // 지구의 반지름 (단위: km)
  var dLat = deg2rad(lat2 - lat1); // 위도 차이
  var dLon = deg2rad(lng2 - lng1); // 경도 차이
  var a =
    Math.sin(dLat / 2) * Math.sin(dLat / 2) +
    Math.cos(deg2rad(lat1)) *
      Math.cos(deg2rad(lat2)) *
      Math.sin(dLon / 2) *
      Math.sin(dLon / 2);
  var c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
  var distance = R * c; // 거리 (단위: km)
  return distance;
}
```
</details>



### :camera: image

<details>
<summary>예시</summary>

![지도](https://github.com/hwangheetae/Database_Project_23-1/assets/62371559/40f239c4-d27d-4060-9a8c-5db6c5962c71)
![지도2](https://github.com/hwangheetae/Database_Project_23-1/assets/62371559/5b090431-b343-4bf4-b550-26cfcd78895f)

</details>
