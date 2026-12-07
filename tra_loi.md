# S01-C4 Quay lui mà giữ dòng của mình

## 1. Xem agent đã đổi những tệp nào

```
$ git status --short
 M src/app.js
 M src/tasks.js
 M test/filters.test.js
```

`src/app.js` là dòng in thời điểm cập nhật của Nam. `src/tasks.js` và `test/filters.test.js` là phần agent sửa (đổi tên trường ngày hạn và sửa mong đợi của một test).

```
$ git diff src/app.js
+console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));

$ git diff src/tasks.js test/filters.test.js
(agent đổi tên trường ngày hạn trong tasks.js và đổi mong đợi 'T1' thành '' trong filters.test.js)

$ npm test
# tests 4
# pass 2
# fail 2
```

## 2. Các lệnh đã gõ và kết quả

Không dùng `git restore .` vì nó sẽ xóa luôn dòng của Nam. Commit dòng của Nam trước, rồi mới bỏ phần agent.

```
$ git add src/app.js
$ git commit -m "In thời điểm cập nhật"
[master 9a72bcf] In thời điểm cập nhật
 1 file changed, 1 insertion(+)

$ git status --short
 M src/tasks.js
 M test/filters.test.js

$ git restore src/tasks.js test/filters.test.js

$ git status --short
(không in gì)

$ git log --oneline
9a72bcf In thời điểm cập nhật
30f1a0f Thêm hàm đánh dấu việc đã xong (4/4 test)

$ npm test
# tests 4
# pass 4
# fail 0
```

## 3. Giải thích

- Dòng của Nam nằm trong đúng một commit mới "In thời điểm cập nhật", chỉ đổi `src/app.js`.
- Phần agent sửa (`src/tasks.js`, `test/filters.test.js`) đã bị bỏ bằng `git restore` chỉ định đúng từng tệp.
- Lần sau có commit để quay về nếu agent làm hỏng.
