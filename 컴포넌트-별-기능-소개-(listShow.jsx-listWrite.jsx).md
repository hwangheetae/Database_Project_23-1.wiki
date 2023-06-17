# listShow/listWrite.jsx

[뒤로가기](https://github.com/hwangheetae/Database_Project_23-1#database_project_23-1)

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

### :camera: image 
<details>
<summary>read</summary>

![read](https://github.com/hwangheetae/Database_Project_23-1/assets/62371559/8261f0dc-a1d6-4943-a363-7809dd6378fd)
</details>

<details>
<summary>write</summary>

![write](https://github.com/hwangheetae/Database_Project_23-1/assets/62371559/f619d63d-e468-4963-9f9b-d1db85aaa294)
</details>

<details>
<summary>delete</summary>

![delete](https://github.com/hwangheetae/Database_Project_23-1/assets/62371559/def88dd4-0c32-4def-bee0-ac20bee5d28b)
</details>