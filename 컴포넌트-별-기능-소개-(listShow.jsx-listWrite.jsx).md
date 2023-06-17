# listShow.jsx

### :memo: listShow
- CRD

### :computer: code
<details>
<summary>데이터 불러오기</summary>

```javascript
  const fetchData = async () => {
    const collectionRef = firestore.collection("ToDo");
    const snapshot = await collectionRef.get();
    const dataList = snapshot.docs.map((doc) => doc.data());
    setDataList(dataList);
  };
```
</details>
