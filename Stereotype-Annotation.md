 
# [@ComponentScan](https://devahoy.com/posts/serving-web-content-with-spring-mvc/)
เป็น annotation ที่บอก Spring ให้ทำการค้นหา แพคเกต hello ว่ามีคลาสไหนทำการ register @Component ไว้บ้าง ซึ่งจะเห็นได้ว่า คลาส GreetingController ได้ทำการ register ไว้เพราะว่ามี @Controller อยู่ (@Controller เป็นส่วนหนึ่งของ @Component


# [@Controller](https://devahoy.com/posts/serving-web-content-with-spring-mvc/)
ใน Spring, ตัว Controller จะเป็นตัวควบคุม HTTP request ต่างๆ ง่ายๆ โดยการใส่ อย่างเช่น ตัวอย่าง GreetingController เป็นตัวจัดการ GET สำหรับ /greeting โดย return เป็น ชื่อของ View กลับมาเพื่อทำการ render เป็น HTML


# [@RequestMapping](https://devahoy.com/posts/serving-web-content-with-spring-mvc/)
เป็น annotation สำหรับ mapping ระหว่าง HTTP request /greeting กับเมธอด greeting() @RequestMapping โดย default นั้น map ทุก HTTP reqeust เช่น GET, PUT, POST ถ้าเราจะเจาะจงว่าจะ map เฉพาะ GET ก็ทำได้เช่น @ReqeustMapping(method=GET) หรือจะเรียกใช้ @GetMapping / @PostMapping


# [@RequestParam](https://devahoy.com/posts/serving-web-content-with-spring-mvc/)
จะทำการ bind ค่าจาก query String parameter name เข้ากับ parameter name ของเมธอด greeting() โดย query String parameter เซตค่า required เป็น false คือไม่บังคับว่าจะต้องมีหรือไม่มีก็ได้ ถ้าไม่มีก็จะใช้ค่า defaultValue แทน โดยค่าของ name ก็จะถูกเพิ่มเข้าไปในออปเจ็ค Model เพื่อสามารถเข้าถึงได้ในหน้า View Template (ใช้ Thymeleaf)


# [@EnableAutoConfiguration](https://devahoy.com/posts/serving-web-content-with-spring-mvc/)
เป็นการตั้งค่า auto configuration ให้เราเองโดยตัว DispatcherServlet โดยที่ไม่ต้องมีไฟล์ web.xml เลย


# [@Service](https://devahoy.com/posts/serving-web-content-with-spring-mvc/)
 ใช้กับคลาสที่เกี่ยวข้องกับ business logic ซึ่ง spring จะทำการ register ใน auto


# [@Qualifier](https://devahoy.com/posts/serving-web-content-with-spring-mvc/)
เป็นการระบุ service ตัวนี้  จะทำงานเป็น DocumentService
@Qualifier("documentService")


# [@Autowired](http://pro7beginner.blogspot.com/2016/01/spring-part-8-2-spring-annotation.html)
คือการฉีดออบเจ็กต์ใดๆให้กับคลาสที่ต้องการใช้ออบเจ็กต์นั้น และมีอยู่ 3 แห่งที่เราสามารถเขียน @Autowired ลงไปได้
1. Member variable
       ตัวอย่าง @Autowired private BookRepository bookRepository;
 
2. Constructor
       ตัวอย่าง @Autowired public BookServiceImpl( ... ) { ... }
 
3. Setter method
       ตัวอย่าง @Autowired public void setBookRepository( ... ) { ... }


# @Repository
ใช้กับคลาสที่เกี่ยวข้องกับ data (DAO)


# [@Transactional](https://medium.com/@aussadawut/pg-spring-annotation-transactional-1-5d64514a6ed2)
ให้ Transaction กับ Data Layer (DAO, Repository) โดยการกำหนด annotation @Transactional เพื่อใช้ในการ query, insert, update, delete
 
กรณีที่เป็น Exception จากการ Programming จะไม่ทำการ Auto Rollback ให้ในกรณีนี้ ต้องเขียนคำสั่งเพิ่มไว้ในส่วนของ Exception เพื่อให้ Rollback ดังนั้น
“TransactionAspectSupport.currentTransactionStatus().setRollbackOnly()


[การเลือกใช้](http://pro7beginner.blogspot.com/2016/01/) 

- ง่ายๆเลยนะครับ หลักๆที่จะใช้มีสามตัวได้แก่ @Component, @Service และ @Repository
 
- โดย @Service และ @Repository สืบทอดมาจากหรือขยายมาจาก @Component
 
- @Component ใช้กับ bean หรือ POJO ใดๆ
 
- @Service ใช้กับคลาสที่เกี่ยวข้องกับ business logic ถ้าอย่างใน spring mvc นั้นเราจะไม่เขียน business logic ไว้ใน controller หรอก แต่เราจะนำมาเขียนไว้ใน service แทนครับ
 
- @Repository ใช้กับคลาสที่เกี่ยวข้องกับ data ดังที่ได้เคยกล่าวไป เช่น เป็นชั้นของ dao หรือที่เรียกว่า database interaction layer เป็นต้น

