# listShow/listWrite.jsx

### :memo: listShow
- CRD

### :computer: code
<details>
<summary>데이터 읽기</summary>

```javascript
  const fetchData = async () => {
    const collectionRef = firestore.collection("ToDo");
    const snapshot = await collectionRef.get();
    const dataList = snapshot.docs.map((doc) => doc.data());
    setDataList(dataList);
  };
```
</details>

<details>
<summary>데이터 쓰기</summary>

```javascript
const ListWrite = () => {
  const navigate = useNavigate();
  const [inputText, setInputText] = useState("");

  const handleInputChange = (event) => {
    setInputText(event.target.value);
  };

  const handleFormSubmit = (event) => {
    event.preventDefault();

    if (inputText.trim() === "") {
      return;
    }

    firestore
      .collection("ToDo")
      .add({
        text: inputText,
      })
      .then(() => {
        alert("Saved!");
        setInputText("");
      })
      .catch((error) => {
        alert("Error detected!");
      });
  };

```
</details>

<details>
<summary>데이터 삭제하기</summary>

```javascript
  const handleDeleteAll = () => {
    const collectionRef = firestore.collection("ToDo");
    collectionRef
      .get()
      .then((snapshot) => {
        const batch = firestore.batch();
        snapshot.docs.forEach((doc) => {
          batch.delete(doc.ref);
        });
        return batch.commit();
      })
      .then(() => {
        console.log("All documents deleted successfully!");
        setDataList([]);
      })
      .catch((error) => {
        alert("Error deleting documents");
      });
  };
```
</details>