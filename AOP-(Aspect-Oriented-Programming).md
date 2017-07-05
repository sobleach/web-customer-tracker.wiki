# [Cross cutting concern](http://yashima.blogspot.com/2007/03/aop.html)
คือ สิ่งที่เราต้องสนใจที่ตัดผ่านสิ่งที่เราสนใจ
ยกตัวอย่างละกัน เราจะทำระบบอะไรสักอย่าง เช่น โอนเงินระหว่างบัญชี จากธนาคารละกันนะ
ในส่วนนี้ concern หลักของ bussiness ก็แค่ ลดเงินของ บัญชีนึง แล้วไปเพิ่มใส่อีกบัญชีนึง

แต่จากระบบนี้ เราจะมี cross cutting concern ที่ตัดผ่านงานเราเยอะแยะเลย เช่น การใส่ใจเรื่อง security authentication, transection management, logging message, presistance, availability ต่างๆ

พวกนี้อาจจะเป็นทั้ง functional หรือ non-function requirement ของระบบก็ได้ค่ะ
จะเห็นว่าในระบบเรานี้ นอกจากส่วน โอนเงิน cross cutting concern เหล่านี้มันลากตัดผ่าน ระบบอื่นๆ อีกเพียบเลย

[ปัญหา](http://www.akexorcist.com/2016/02/when-i-was-introduced-to-the-aop-and-used-aspectj-in-android-development.html)
* มีโค๊ดที่ต้องการแทรกเข้าไปใน Method ของโค๊ดชุดเก่า
* โค๊ดดังกล่าวไม่ได้ส่งผลกับโค๊ดชุดเก่าโดยตรง
* ต้องการแทรกในโค๊ดเก่าหลายๆ Method แต่ก็ไม่ได้แทรกเข้าไปในทุกๆ Method
* ไม่อยากให้โค๊ดที่ต้องการแทรกเข้าไปส่งผลกับใน Method นั้นๆจนทำให้มันวุ่นวายยุ่งเหยิงและเสียเวลาเพื่อแก้ไขมันโดยใช่เหตุ

![](https://2.bp.blogspot.com/-u70gtvsmJmQ/VrbDjPzR0TI/AAAAAAAA5Cw/TE0FCVNNjGc/s1600/002.jpg)

# AOP (การโปรแกรมเชิงลักษณะ)
เป็น paradigm สำหรับแก้ปัญหาความซ้ำซ้อนของ code แนวขวาง
(crosscutting concern) AOP พิจารณาจุดใน program flow เช่น constructor, method
และอื่น ๆ เป็น **joinpoint** abstraction และยอมให้จับกลุ่มจุดเหล่านั้นด้วยคำอธิบาย
เรียกว่า **pointcut** สำหรับ code ที่จะให้ทำงานที่ pointcut จะเรียกว่า **advise** code
ซึ่งจะสามารถระบุได้ว่าจะให้ทำงานในตำแหน่งอ้างอิงใดกับจุดที่รวบไว้โดย pointcut นั้นๆ 
เช่น

**before**,  ก่อนที่ Method จะเริ่มทำงาน
![before](https://1.bp.blogspot.com/-xnSOqRQ-KeQ/VrbY_BT_tqI/AAAAAAAA5DY/_oGMow7ksg4/s1600/005.jpg)
**after**,  หลังจากที่ Method ทำคำสั่งจบ (ไม่ว่าจะเป็นจบด้วยดีหรือว่าเกิด Error กลางคัน)
![after](https://1.bp.blogspot.com/-M3PZw4Jyyh0/VrbZqBv-trI/AAAAAAAA5Dk/Toq7Jea5qpU/s1600/006.jpg)
**around**, แทนที่คำสั่งของเดิม
![around](https://2.bp.blogspot.com/-bZXqxy1v5Nc/VrbZqZDrYrI/AAAAAAAA5Do/r-8gOB54Y30/s1600/007.jpg)
**AfterReturning**,  หลังจาก Method ทำงานเสร็จแล้วและกำลังส่งข้อมูลกลับไป
![AfterReturning](https://3.bp.blogspot.com/-xLXEo8FSW8k/VrbaZdBUDVI/AAAAAAAA5D8/oUTCLpX4DYY/s1600/008.jpg)
**AfterThrowing**, หลังจาก Method ทำงานแล้วเกิด Error กลางคันทำให้ต้องส่ง Exception กลับไป
![AfterThrowing](https://3.bp.blogspot.com/-CC7hXslSkWQ/VrbaQnzGByI/AAAAAAAA5D0/JKx18_X_ztc/s1600/009.jpg)

นอกจากนี้ AOP ยอมให้ประกาศ field, method และอื่น ๆ เพิ่มเข้าไปใน code เดิม
ซึ่งเรียกว่า introduction หรือ inter-type declaration และทั้งหมด
ก็รวบอยู่ในหน่วย ๆ เดียวเรียกว่า aspect

**Proxy-based AOP**
Spring framework ดังสุดในกลุ่มนี้ (อย่างน้อยก็จากมุมมองของผม) สำหรับ aspect ที่ spring เน้น
ก็คือ Transactional และอื่น ๆ เมื่อมองจาก AOP การจัดการ transaction ก็เป็นเพียง aspect เดียวเท่านั้นครับ
ซึ่งจริงๆ เราสามารถสร้างและใช้ aop ได้ในหลายแนวทาง การติดอยู่กับ aspect ที่มีมากับ framework หนึ่ง ๆ
จะทำให้ code บางส่วนซ้ำซ้อนในที่สุด

ผมจึงคิดว่าจุดที่ต้องส่งเสริมกันคือความเข้าใจพื้นฐานในการแยก aspect ออกจาก object-orieted code
และที่อยากให้หลายท่านลองกันก็คือ aspectj ครับ

![proxy](https://docs.spring.io/spring/docs/current/spring-framework-reference/html/images/aop-proxy-call.png)

**Aspect-Oriented System**
AspectJ เป็นภาษาและระบบ aspect สำหรับ Java ที่พูดได้ว่า powerful ที่สุด ใน AspectJ 1.5 ที่เพิ่ง released
เมื่อต้นปีได้สนับสนุน Java 5 อย่างเต็มตัวทั้งในเทอมของภาษาและสถาปัตยกรรม
AspectJ 1.5 สนับสนุนการประกาศ pointcut สำหรับ annotation และทำงานร่วมกับ generic ได้
Java 5 อนุญาตให้ระบุ agent สำหรับเปลี่ยนแปลง bytecode ขณะ load class ขึ้นไปประมวลผล
และ AspectJ 1.5 ก็ใช้ความสามารถนี้ได้อย่างดี

Aspect Refactoring
แนวคิดในการสร้างและใช้ aop อยู่ที่พื้นฐานความเข้าใจในการแยก aspect ออกมาจาก object-oriented code ครับ
เราจะเห็นประโยชน์ของ aop ชัดขึ้นไปอีกระดับนึงตามตัวอย่างนี้ครับ
เมื่อ code ชุดนึง maintain ด้วยทีม A และเป็น production แล้ว
ทีม B ถูก set ขึ้นเพื่อแก้ปัญหาบางอย่างที่ต้องเพิ่มความสามารถให้ code หลัก
ทีม B เข้าถึง source code ได้แต่การ patch code ที่มีการกระจายตัวสูงทำให้ต้องแก้ไข code แทบทุกไฟล์ใน project
วิธีการที่ ทีม B สามารถทำได้ด้วย AOP ก็คือ เลือก code มาบางส่วน และเริ่มต้นพัฒนาด้วย OOP ก่อน เมื่อเห็นว่า code ทำงานได้แล้ว
ก็พิจารณาจุดตัด (joinpoint) และดึง code ส่วนที่เพิ่มเข้าไปใหม่เหล่านั้นออกมาเป็น aspect
จากนั้นก็ทดสอบสร้าง pointcut เพื่อให้ aspect ที่สร้างขึ้นสามารถสาน (weave) เข้าไปใน code ทั้งหมดได้
โดยการ test ควรทำด้วย static weaving (การสาน code ที่เปลี่ยนแปลง .class ตั้งแต่เวลา compile โปรแกรม)
เมื่อ test ระบบเรียบร้อยแล้ว และคาดหวังว่าระบบจะทำได้โดยไม่มีข้อผิดพลาดแล้ว ก็ให้แยก aspect ออกมาเป็น .jar ต่างหาก
และใช้ javaagent เป็นตัวทำ load-time weaving ขณะ runtime และ deploy ลง container
ด้วยแนวคิดจากตัวอย่างที่ผมยกขึ้นมาจะเห็นได้ชัดว่ามีการแบ่งความรับผิดชอบชัดเจนมาก
ขึ้นใน team นั่นคือ
ทีม A สามารถ maintain code หลักต่อไปได้ และ ทีม B เพิ่มความสามารถให้ระบบได้โดยที่ไม่ต้องไปทะเลาะกับทีม A
เช่นเมื่อระบบรวน ทีม B ก็สามารถยกเลิก aspect ได้โดยปิด javaagent และแยกได้ชัดเจนว่า bug ที่เกิดขึ้นเนื่องจากระบบเดิมหรือตัว aspect ใหม่

คิดว่าแนวทางที่ผมเขียนมานี้คงทำให้หลาย ๆ ท่านได้ idea ในการสร้าง aspect เองเพื่อใช้ในองค์กรนะครับ

จากคุณ cblue แห่ง narisa.com http://www.narisa.com/forums/index.php?showtopic=11868

แหล่งอ้างอิงข้อมูล
* [Spring framework AOP](http://www.slideshare.net/taemonz/spring-framework-aop-23721816)
* [Weaving aspects in PHP with the help of Go! AOP library](http://www.slideshare.net/lisachenko/weaving-aspects-in-php-with-the-help-of-go-aop-library)
* [AOP :: Aspect-Oriented Programming](http://mephisto.punneng.net/2007/4/11/aop-aspect-oriented-programming)
* [AOP คืออะไร?](http://www.narisa.com/forums/index.php?app=blog&blogid=15&showentry=1141)
* [AOP คืออะไร](http://yashima.blogspot.com/2007/03/aop.html)
* [การเขียนโปรแกรมแบบ AOP ด้วย AspectJ](http://km4uth.blogspot.com/2007/10/aop-aspectj.html)
* [@AspectJ cheat sheet](http://blog.espenberntsen.net/2010/03/20/aspectj-cheat-sheet/)
* [AOP : ตอนที่ 1 AOP คืออะไรและใช้ทำอะไร](https://oslc.wordpress.com/2006/12/26/%E0%B8%95%E0%B8%AD%E0%B8%99%E0%B8%97%E0%B8%B5%E0%B9%88-1-aop-%E0%B8%84%E0%B8%B7%E0%B8%AD%E0%B8%AD%E0%B8%B0%E0%B9%84%E0%B8%A3%E0%B9%81%E0%B8%A5%E0%B8%B0%E0%B9%83%E0%B8%8A%E0%B9%89%E0%B8%97%E0%B8%B3/)
* [Aspect-oriented programming@Wikipedia](https://en.wikipedia.org/wiki/Aspect-oriented_programming)