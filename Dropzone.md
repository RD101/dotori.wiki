## 아이템 타입별로 dropzone 옵션을 다르게 주고 싶을 때
1. add*아이템타입*-file.html
    - Dropzone form태그에 id를 설정해준다.
    - *아이템타입*Dropzone으로 설정한다.
    ```html
    <form id="hdriDropzone" action="/uploadhdri-file" method="post" class="dropzone" enctype="multipart/form-data">
        <div class="fallback">
            <input name="file" type="file" />
        </div>
    </form>
    ```
1. dropezone.js
    - Dropzone.options.*아이템타입*Dropzone={}안에서 옵션을 설정한다
    ```js
    Dropzone.options.hdriDropzone = {
      maxFiles: 1,
    }
    ```

## 수동으로 파일을 업로드할 때
1. autoProcessQueue를 false로 설정한다.
1. 업로드 버튼을 누를 때 `.processQueue()`가 실행되도록 한다.
```js
Dropzone.options.hdriDropzone = {
  autoProcessQueue: false,
  init: function () {
    // 최초 dropzone 설정시 init을 통해 호출
    var submitButton = document.getElementById("btn-upload-file");
    var currentDropzone = this; //closure
    submitButton.addEventListener("click",
      function () {
          currentDropzone.processQueue(); // 파일을 수동으로 전송한다.
      }
    );
  }
}
```
