> Edit Review = ผู้ใช้สามารถแก้ไข Review ในสถานที่ให้บริการด้านสุขภาพจิต (Service Center) ได้
## User Flow
<img width="1112" alt="Screen Shot 2565-01-23 at 21 58 38"  src="https://user-images.githubusercontent.com/56270434/151566332-bfb9a3f1-5101-440d-aa89-d0a390d9b5ad.jpg" >

1. เมื่อ User เข้าใช้งานเว็บก็จะพบกับหน้า Main
2. Click Service Center Tab จากหน้า Main จากนั้นจะเข้าสู่หน้าสถานที่ให้บริการด้านสุขภาพจิต (Service Center)
3. Click สถานที่ให้บริการด้านสุขภาพจิต (Service Center) ที่สนใจ จากนั้นจะเข้าสู่หน้าสถานที่ให้บริการด้านสุขภาพจิต (Service Center) ที่มีข้อมูลรายละเอียดต่าง ๆ
4. Click ปุ่มที่อยู่มุมขวาบน แล้วเลือก edit จากนั้นพิมพ์ข้อความที่ต้องการแก้ไขลงไป
5. Click ปุ่ม Save เพื่อแก้ไข Review ในสถานที่ให้บริการด้านสุขภาพจิต (Service Center)

## UI Flow
<img width="1112" alt="Screen Shot 2565-01-23 at 21 58 38"  src="https://user-images.githubusercontent.com/56270434/151567182-ecb5ea68-71cf-4596-8952-b42754e75d0a.jpg" >

## Acceptance Tests

[[View more Edit Review Acceptance Tests|https://docs.google.com/spreadsheets/d/1PMoVWXaHRhBBFKYbXrKl7MW9fPBBD154T3PDP0MTc5E/edit#gid=271924824]]

## Technical

### Frontend

### Backend

1. Design API

   * Main Page
     * [getProfile](https://github.com/pspapleng/Project-SW-dev-tool-env-14/wiki/API-document#getprofile)
   * Service Center Page
     * [getAllServiceCenter](https://github.com/pspapleng/Project-SW-dev-tool-env-14/wiki/API-document#getAllServiceCenter)
     * [getFavoriteByUserId](https://github.com/pspapleng/Project-SW-dev-tool-env-14/wiki/API-document#getFavoriteByUserId)
   * Detail Service Center Page
     * [getServiceCenterById](https://github.com/pspapleng/Project-SW-dev-tool-env-14/wiki/API-document#getServiceCenterById)
     * [getReviewByServiceCenterId](https://github.com/pspapleng/Project-SW-dev-tool-env-14/wiki/API-document#getReviewByServiceCenterId)
     * [updateReviewById](https://github.com/pspapleng/Project-SW-dev-tool-env-14/wiki/API-document#updateReviewById)

2. เขียนโค้ดโดยใช้ NestJS
3. Test API ด้วย Postman
4. Deploy โดยใช้ Docker ในการ Deploy

### Database

***

<a href="#top">Back to top</a>