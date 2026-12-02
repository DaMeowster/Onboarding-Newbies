# Docker Foundations

Docker is a platform for running applications in isolated environments called containers.

It introduces a standardized way to package and execute software across different environments, without depending on the underlying system configuration.

Instead of installing dependencies directly on a machine, applications are bundled into portable units that can run consistently wherever Docker is available.

---

### ⏳ Timeline
Estimated Duration: 1 Day

Day 1 – Docker Core Concepts  
- Containers vs Virtual Machines  
- Images, Containers, Dockerfile  
- Networking & Storage  
- Security & Isolation  
- Build strategies (Docker, Kaniko, DinD)

---

### 📚 Resources
- [Docker Documentation](https://docs.docker.com/)
- [Docker Hub](https://hub.docker.com/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Kaniko Documentation](https://github.com/GoogleContainerTools/kaniko)
- [OCI Specification](https://opencontainers.org/)

---

# Docker Core Concepts

### ❓ Guide Questions

1. **What is Docker and what problems does it solve?**  
   Explain what a container is, how it differs from a virtual machine, and why containers are useful in modern systems (portability, consistency, isolation).

A:

עם Docker אנחנו מריצים תוכנות בcontainerים. כשיש לנו וירטואליזציה, יש לנו את הhypervisor שרץ מעל החומרה או מעל מערכת הפעלה אחרת ומעליו הvirtual machines רצים כתהליכים. פה אנחנו בעצם עושים וירטואליזציה לחומרה ולרוב (אפשר אחרת) המערכת הפעלה בVM יחשוב שיש לו שליטה מלאה על החומרה והhypervisor יצטרך לזייף את זה. כל virtual machine מכיל מערכת הפעלה. לעומת זאת, בdocker וcontainerים, הcontainer מכיל רק את הuser space כאשר כל הcontainerים רצים על אותו הkernel. כלומר יש להם חלק ממערכת ההפעלה והם כולם חולקים חלק אחר. כל הcontainerים רצים על host machine מרוחק. בזכות זה שלכל אחד מהם יש user space משל עצמו יש לנו הפרדה. העובדה שהם כולם חולקים את אותו הkernel מאפשר לנו עקביות וזה שהם מכילים את כל הקוד אצלם כדי להתחיל לרוץ על כל host machine מאפשר לנו פורטביליות שלא צריך לשנות את הקוד. זה שלא צריך שכפול של הקרנל גם שומר לנו מקום. 

2. **What are the core Docker components and how do they interact?**  

A:

יש כמה רכיבים עיקריים בDocker. ראשית, יש את הDocker client. זה הרכיב שהמשתמש מתקשר איתו כשכותבים docker run או docker build בטרמינל. הוא לא מבצע את הפעולות עצמן, אלא הוא שולח אותן לDocker engine. יכול להיות ששניהם רצים על אותו מכונה אבל זה לא חייב להיות המצב בזכות התקשורת שנכנס אליה בשאלת ההמשך. בנוגע לDocker engine, הוא רץ כל הזמן ברקע ומאזין לבקשות API שהוא מקבל מהDocker client. הוא אחראי על לבנות imageים, להריץ containerים, לנהל volumeים ותקשורת בין containerים. יש את הimageים שהם read only ומכילים הוראות על יצירת הcontainer. בנויים משכבות, ככה שלבנות מחדש image אחרי שינוי זה יחסית מהיר כי רק צריך לבנות את השכבה שהשתנתה. הם נבנים על ידי dockerfile שמכיל את ההוראות. כפי שאמרנו הcontainer הוא ממש מופע הריצה של הimage. הוא מכיל את הimage ועוד שכבה נוספת שבה נכתבים הדברים שנוצרים בזמן ריצה. יש את הregistry ששם הdocker images שמורים. אפשר להשתמש נגיד בDocker hub. אפשר לעשות Push,pull לimageים. יש גם את הvolumes שהם התקני אחסון שרידים שלא תלויים בcontainer שאף לחבר אותו עליהם על מנת שהמידע לא יהיה נדיף. יש גם רשתות וירטואליות שמאפשרות לcontainerים לתקשר אחד עם השני ועם מערכות חיצוניות. 

3. **How do networking and storage work in Docker?**  
   Explain:
   - Container networking (bridge, host, ports)  
   - Communication between containers  
   - Volumes vs bind mounts  
   - When to use persistent storage

A:

יש כמה סוגי networking בdocker. הכי פשוט והדיפולטי זה bridge, שזה דרייבר שמאפשר לקונטיינרים שעל אותו הhost לתקשר אחד עם השני. הוא מתנהג כמו switch וירטואלי ונפרד לחלוטין מהhost network. יש את הגישה של host network שהקונטיינרים משתמשים בIP של הhost. יותר מהיר כי אין שכבת אמצע, אבל פחות בטיחותי כי הcontainer יותר חשוף לעולם החיצוני. יש overlay network שמאפשר לcontainerים שבhostים שונים לתקשר. יש גם את Ipvlan שנותן לcontainerים כתובות IP מהרשת של הhost. הbind mount זה דרך לתת לcontainerים גישה לקבצים ותיקיות בhost. כל שינוי שם יתעדכן ויופיע בשני הצדדים. לעומת זאת הvolume זה אחסון שהdocker מנהל והוא נפרד מהhost filesysem. שניהם שרידים. אם נגיד אני מריץ תוכנית שכותבת לוגים, חשוב לי מאוד שהלוגים ישמרו גם אם הcontainer נופל, אפילו בעיקר אם הוא נופל כדי שאני אדע מה קרה. לכן שרידות קריטית.

4. **What are the security and isolation risks in Docker?**  
   Discuss:
   - Namespaces and cgroups (high-level)  
   - Running containers as root vs non-root  
   - Image vulnerabilities and best practices

A:

יש את הnamespaces ואת הcgroups בlinux. הnamespace מגדיר את מה שהcontainer יכול לראות. הוא יכול לראות רק את התהליכים, קבצים ואת ההרשאות שלו. זה גם נותן לנו הפרדה רשתית. אם לא היו לנו namespaces, אז היה לנו בעיה שcontainerים יכולים להפריע אחד לשני ובעיה באחד עלולה להקריס את כולם. הcgroups שזה control groups מגדירים כמה משאבים כל cgroup, במקרה שלנו container, יכול להשתמש בהם. להריץ container כroot אומר שיש לו הרשאות מלאות מעל מערכת ההפעלה והוא יכול לבצע כל פעולה בלי הגבלה בhost. לעומת זאת, rootless חיים בתוך הnamespace שלהם, מוגבלים אליו הרשאתית ולא יכולים סתם לבצע פעולות בhost. הראשון מאפשר יותר גמישות, השני יותר ביטחון. יכולות להיות חולשות בimageים ולא נרצה לעבוד עם כאלו עם חולשות כי זה מסוכן ומאפשר פרצות, לדוגמה Docker hub יכול להציג על חולשות ברמות שונות של image ובכך אנחנו יכולים להיות יותר מודעים לסיכון ולהמנע מהimage. הכלי docker scout יכול לבצע סריקה לחולשות, גם Synk עושה את זה לפי הdockerfile. 

5. **How are Docker images built in different environments?**  
   Compare:
   - Standard Docker build  
   - Docker-in-Docker (DinD)  
   - Kaniko  
   Explain when each approach is used (e.g., CI/CD pipelines, Kubernetes).

A:

בbuild סטנדרטי הDockerfile נקרא שורה שורה ועבור כל פעולה שמשנה את הfilesystem נוצר container זמני מהimage החלקי שיש בינתיים, אליו מוספים הקבצים, והתוצאה היא commit שמכיל רק את השינויים כlayer של הimage. אם הפעולה היא רק metadata אז פשוט קובץ המטאדאטא של הjson מתעדכן. בDinD, אנחנו מריצים docker engine בתוך הcontainer. ההרצה שלו מתבצעת בcontainer אחר שהוא הsidecar שאליו אנחנו מתחברים עם docker socket. ואז אנחנו עושים את כל הפעולות בcontainer שלנו בזמן שהengine רץ בשני. 
הכלי Kaniko בונה imageים בתוך container או kubernetes cluster ללא הצורך בdocker engine. הוא מריץ בעצמו את כל השורות של הdockerfile בuserspace ויוצר את הimage בעצמו ולאחר מכן עושה לו push לregistry. אם אני עובד עם kubernetes, אז אני ארצה לעבוד עם kaniko כי הוא מאפשר לי לעשות את זה בלי הצורך בdocker engine עצמו ובלי תלות בdocker. אם יש לי CI/CD אז יש נוחות בdocker in docker שהbuild שלי רץ במקום נפרד. 


### Skila Questions

1. Which file is the docker image?

קבצי .tar. כל שכבה של הimage שמור כtar archive נפרד בקובץ. יש גם מידע metadata על הimage ששמור בjson. יש את הmanifest files שמתאימים גרסאות image לlayers. יש את הrepositories file שמתאים שמות של imageים לIDs שלהן. 

2. How do you determine the architecture in terms of OS, like ubuntu in docker?

מוגדר בbase image שאנחנו משתמשים בו. 

3. Compare the commands: run, cmd, entrypoint

כפי שכתוב בהמשך, RUN מריץ את הפקודה בזמן הbuild. לעומת זאת, הפקודה בcmd היא הפעולה הראשונה שתתבצע בcontainer. 
אם יש לנו cmd ואנחנו כותבים פקודה לאחר שם הimage בהרצה, הוא דורס את הcmd. לעומת זאת, אם יש לנו entrypoint אז מה שאנחנו כותבים אחרי זה עושה append לפקודה שכתובה. אפשר לשלב אותם ביחד ואז פשוט הcmd עושה append אחרי הentrypoint.

4. What commands are in a dockerfile?

יש כמה פקודות

FROM - 
מגדיר לי מה הbase image. אם אני לא רוצה base image בכלל אז אני כותב FROM scratch שזה בונה מimage הכי בסיסי.

WORKDIR - 
ליצור תיקייה בcontainer שהיא תהיה הworking directory. 

COPY - 

להעתיק דברים ממערכת הקבצים אל תוך הImage.

ADD - 

כמו COPY אבל אם מדובר בtar archive files הוא עושה להם extract באוםן דיפולטיבי. כנ"ל הוא גם מוריד מקישורים ויכול לעשות clone לrepos. 

RUN - 

מריץ את הפעולה בזמן הbuild. התוצאה נשמרת בimage. לדוגמה, להוריד חבילה. 

EXPORT - 

שומר על איזה port האפליקציה מאזינה לפי מה שהוא מקבל.

CMD - 

הפקודה הראשונה שהcontainer יריץ כשהוא מתחיל. 
EXPOSE - 

מסמן בדוקומנטציה לאיזה port של הcontainer אמורים להתחבר לתקשורת. 

ENV - 

להגדיר environment variables שתהליכים בcontainer יכולים להשתמש בהם. 

ARG -

להגדיר משתנים שמועברים לdockerfile בזמן בנייה. 

LABEL - 

להוסיף מטאדאטא לimage. 

VOLUME - 

להגדיר את הmount path בcontainer לvolume.


5. Where does the volume sit?

בhost, אפשר לראות אותו עם docker volume inspect.


6. Is the docker client a must have? can you do REST communication directly to the engine/daemon?

זה אפשרי לדלג עליו ושהdaemon יהיה exposed אבל זה מאוד לא מומלץ. ככה תוקף יכול להשיג גישה מלאה לengine, ליצור container עם mount לאזור רגיש ולערוך אותו מתוך הcontainer. 

7. Do you write the name of the image in the dockerfile or the build command in the cmd?

כותבים בbuild command בcmd

8. What do you need to do in docker in docker to run docket commands? 

להוריד docker ולמשוך את הdockerindocker image. לאחר מכן, להריץ את הimage עם הרשאות privileged. ואז docker execute. משם אפשר לבצע פקודות docker כרגיל.

9. What is docker commit?

פקודה שמאפשרת ליצור image מcontainer. הimage יכלול את הbase image וכל השכות החדשות שנוצרו עקב שינויים מריצת הcontainer. באופן אוטומטי הcontainer וכל מה שרץ בו נעצר בזמן יצירת הimage, אפשר לכבות את זה אבל אם נותנים לדגל pause את הערך false. נותנים את שם הrepo שאליו נרצה לשלוח את הimage ואת הtag שלו. אפשר גם לכתוב שינויים בפקודה. 

10. What is docker . ignore? What decides what is in the image in docker build?

מציין מאיזה קבצים להתעלם בbuild ולא להביא לdocker engine. בהתחלה הכל חוץ משם נשלח לdocker engine, ואז לפי פקודות כמו COPY וADD הוא מכניס לimage.

11. What two commands open a port? and their differences

יש את -p בהרצת container שמתאים host port מסוים לcontainer port מסוים. אפשר כמה ביחד.
יש את -P שמתאים את כל הexposed ports של הcontainer לportים אקראים של הhost.

12. Do you have to pull an image from the artifactory to run it?

כן. אתה לא בהכרח חייב לכתוב pull, אבל חייב לעשות לזה pull כי אתה צריך גרסה.

13. What's the main usage of docker compose?

אפשר בקובץ אחד להגדיר את כל הארכיטקטורה והרכיבים. אפשר לכתוב רק פקודה אחת. מבחינת תלויות, הכל מוגדר בקובץ אחד ולכן אם זה יעבוד בסביבה אחת זה יעבוד בכל מקום ויש עקביות. 

14. What is docker start?

מפעיל container שעשו לו pause.

15. What happens if amn image doesn't get a name in build? can you change an image's name?

לא יהיה לו שם. אפשר לעשות tag עם שם אחר שמתייחס לimage. החבר'ה בלי שם נקראים dangling.

16. What is docker prune?

מוחק את כל הdangling images.

---

### 🔄 Alternatives
Assignment: Compare two virtualization approaches:

- Virtual Machines (VMs) vs Containers

Deliverable:
- 1–2 sentences comparison  
- Include a real-world use case for each

Goal:
Understand the trade-offs between full virtualization and container-based isolation.

---

### 🎯 User Story & Scenario

Assignment: Describe a real-world usage of Docker.

Deliverable (2 paragraphs):

- Describe a service (e.g., API) that is packaged using Docker  
- Explain how it is built (Dockerfile), stored (registry), and deployed  
- Describe briefly how containers help ensure consistency across environments
