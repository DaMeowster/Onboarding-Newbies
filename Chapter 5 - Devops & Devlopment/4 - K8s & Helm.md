# Container Orchestration Foundations: Kubernetes & Helm

Before deploying production-grade services, it is important to understand how container orchestration works.

This module introduces Kubernetes and Helm as the standard tools for managing containerized applications at scale.

The goal is to understand *how systems are deployed, configured, and managed*, and to gain hands-on experience using real-world labs.

---

### ⏳ Timeline  
Estimated Duration: 2 Days  

**Day 0.5 – Theory & Concepts**  
- Kubernetes core architecture    
- Helm fundamentals and packaging
- Introduction to GitOps

**Day 1.5 – Hands-On Labs**  
- Kubernetes practical labs  
- Helm chart deployment  
- Debugging and inspection
- K8s & Openshift Concepts  

---

### 📚 Resources  
Use the resources below as your primary reference:

- [Kubernetes Documentation](https://kubernetes.io/docs/)  
- [Helm Documentation](https://helm.sh/docs/)  
- [OpenShift Documentation](https://docs.openshift.com/)
- [K8s & Openshift Concepts.md](https://github.com/netagolani/Onboarding-Newbies/blob/refactor/openshift/Chapter%204%20-%20Devops%20%26%20Devlopment/assets/K8s%20%26%20Openshift%20Concepts.md) - Must Knows

---

# Day 1 – Kubernetes & Helm Concepts

### ❓ Guide Questions

1. What is Kubernetes, and what problems does it solve compared to running containers manually on vm?  

A:

כלי שמנהל ומתזמן containerים. במקום שאני אדאג לכל הcontainerים ידנית, זה חוסך לי את העבודה ויודע לבצע scaling בעצמו. אם אני פתאום לא צריך containerים הוא ידע לשחרר אותם בשביל המשאבים. יש שם שכבות הגנה וload balancing בין מכונות שונות.


2. You deploy a deployment specifying replicas: 3 to your cluster, but a node crash reduces the running pods to 2. How does the Kubernetes Controller Manager detect and resolve this discrepancy between the manifest and the cluster? (include `declarative manifest`, `reconciliation` and `controller managers` in your answer)

A:

הcontroller manager מבצע את התהליך state reconciliation שבו הוא משווה בין הstate הרצוי של 3 replicas שבmanifest לstate הנוכחי ששניים רצים. לאחר מכן הreplication controller מתחיל pod חדש. 


3. Describe the main Kubernetes components and architecture.  
   Include: cluster, nodes, control plane, kubelet, API server, etcd, controllers.

A:

הארכיטקטורה של Kubernetes בנויה משני דברים עיקריים, הcontrol plane והworker nodes. שניהם ביחד מגדירים את הcluster. הworker nodes עושים host לpodים שמכילים את התוכנות אפליקציה שרצות. הcontrol plane אחראי על הניהול של הworkerים והpodים. לדוגמה, תזמון והרמת podים נוספים כשאין מספיק. איך הוא עושה את זה? דרך כמה תתי רכיבים שונים שהוא בנוי מהם. יש את הAPI server שהוא הfront end. אפשר לתקשר איתו בעזרת REST API דרך הkubectl או דרך הUI ממש. יש לו high availabity וscalability בעזרת horizontal scaling. עכשיו מפה זה כבר מעלה אתגרים, אם יש לנו כמה שרתי API איך אנחנו יודעים לתזמן את הקריאות והכתיבות שלהם שתהיה אמת אחת? מאיפה הם ישיגו את המידע שלהם וישמרו אותו? צריך מקום עקבי לשמור בו את עדכוני הstate. הוא שומר את המידע על הcluster במקום שנקרא הetcd, שהוא key value store עקבי ומאוד זמין. איך זה מתבצע? הetcd cluster בוחר leader שכל הכתיבות הולכות אליו. הוא כותב את הכתיבות האלו בlog שלו, נותן אותם לשאר הnodes שידעו לשמור את זה אצלם ועושה commit לכתיבה רק אחרי שלפחות רוב עשו את זה. אם הוא קורס, שאר הnodes עושים בחירות על מי נהיה מנהיג. ככה אנחנו שורדים עד חצי קריסות. כן יש פה תקורה של הכתיבה עד שכל התהליך הרשתי מסתיים, אבל זו ההקרבה שלנו בשביל השרידות. כל פעם שיש כתיבה חדשה אין דריסה, אלא נוצרת גרסה חדשה. ככה אנחנו בעצם מסוגלים לעשות rollbacks. זה נקרא resourceversion, לכל אובייקט יש revision number. לכן יש לנו compactions כדי שהetcd לא ימשיך לגדול במימדים עצומים מדי. יש גם דהפרגמנטציה כדי אשכרה לפנות את המקום. יש גם quota שאם הוא מגיע אליה הוא לא יקבל כתיבות נוספות ואז כל הcontrol plane לא מקבל שינויים. הגודל הדיפולטי הוא 2GB, אפשר לשנות עם -quota-backend-byte. אם עוברים את 8GB הוא נותן לך אזהרה שזה כנראה מוגזם. בגלל חסרונות של הetcd יש את kine שאפשר להחליף את הetcd בDB עם API לפני כן והAPI server בכלל לא מודע לשינוי. הרכיב הבא הוא הkube scheduler. הוא מאזין לpodים שנוצרים שאין להם nodeים משוייכים אליהם, ובוחר node שהם ירוצו עליו. כמובן יש המון החלטות שם, לפי הגדרות משאבים, מגבלות תוכנה וחומרה וכו'. לאחר מכן יש את הkube controller manager. רכיב שמריץ תהליכים לוגיים שונים שכל אחד מהם אחראי על ניהול רכיב לוגי אחר. לדוגמה, יש את הnode controller שאחראי על לזהות מתי node נופל. הjob controller שמאזין לjobים ויוצר להם podים שירוצו. הcloud controller manager שהוא כמו הcontroller אבל לדברים שקשורים לcloud. מקשר בין הcluster לAPI של הAPI של הcloud provider. אם אני סתם מריץ kubernetes אצלי הוא לא בהכרח יהיה קיים. זה מסכם את הcontrol plane. בנוגע לworker nodes, כל אחד מהם גם מכיל כמה רכיבים. הkubelet יושב על הnode ומקבל פקודות מהAPI server, מוודא שהcontainerים מתחילים ועוברים ריסטרט כשצריך ונשארים בריאים. הוא זה שרושם שהnode קיים כדי שיוכלו לתזמן לשם podים, הוא עושה את זה בכך שהוא פונה לAPI server. מאזין לAPI server לassignments של podים לnode (שהscheduler ארגן) ומוודא שהכל רץ כמו שצריך. מבצע health checks. יש כמה סוגים של health checks. יש liveness probe, שבודק האם הcontainer רץ כראוי. אם לא, אז הcontainer נגרט ונוצר אחד חדש. יש readiness probe שאם יש עליו עומס אז הוא מנותק מהservice ולבסוף startup probe שרץ רק בהתחלה ולא במהלך הריצה כמו האחרים, ובודק שהתהליך בcontainer אכן התלחיל. יש את הkube-proxy שיושב בnode ואחראי על התקשורת לnode דרך הserviceים. הוא עובר אימות עם הAPI Server ואז כשיש שינויים רלוונטים הAPI Server מדווח עליהם לproxy. הproxy שומר אותם אצלו כחוקי NAT, מיפוי מהService IP לPOD IP. יש כמה דרכים שונות להגדיר את זה. יש גרסת IPTables שרוכבים על הפיצ'ר הזה שכבר קיים בלינוקס והproxy יותר כותב את החוקים לשם ומשם זה מנוהל לבד. הבעיה שהוא סדרתי ולא מבוזר ולכן יש IPVS שעושה את זה באופן מבוזר וכך זה הרבה יותר מהיר. יש VFP שזה כמו IPTables אבל בWindows. לבסוף יש את הcontainer runtime שהוא הרכיב התוכנתי שאחראי על להריץ את הcontainerים, למשוך תמונות להתחיל תהליכים להגדיר namespaces וכו'. 


4. What is Helm, and why is it used?  
   Explain charts, values.yaml, templating, and how Helm simplifies deployments.

A:

הרעיון הוא ככה. בk8s אנחנו עדיין צריכים הרבה קבצי manifest בשביל לעשות deploy לאפליקציה. במקום שיהיו לנו המון גרסאות שנעבוד איתן באופן ידני לכל קובץ עבור סביבות שונות וגרסאות שונות, אפשר לאחד את כולם ביחד למה שנקרא helm chart. בזכות helm, אנחנו יכולים לעשות deploy לchart שמכיל הכל בפקודה אחת. אפשר גם ככה להעביר את הכל מוכן לאנשים שאנחנו עובדים איתם. אנחנו גם יכולים להזריק ערכים אל תוך הchart בתוך הפקודה או בעזרת templating וקובץ values, מה שחוסך עוד יותר עבודה ומקל על שינויים. גם אפשר לבצע rollback נורא בקלות. לכן בסופו של דבר לכל microservice יהיה helm chart משלו ובכל סביבה יהיה לנו קובץ values שונה. אפשר בקלות לכתוב הכל בci/cd. כל פעם שעושים install או upgrade נוצר revision חדש ששמור כkubernetes secret, שמחזיק את הmanifests, charts version והvalues. הrollback יוצר revision חדש. מהזווית של helm זה כמו upgrade. אפשר עם dryrun להציג את מה שזה היה אם הrollback היה קורה. בגלל שזה שמור תחת הnamespace אם הוא נמחק אז כל ההיסטוריה נמחקת, אלא אם כן מגבים אותו בSQL Backend שאפשר לקנפג עם HELM_DRIVER.


5. What is GitOps? Compare GitOps to DevOps. What is ArgoCD? Describe the basics operations in ArgoCD. Describe what is Iac and why do we need to use it? 

A:

כמו DevOps גם GitOps זו גישה לניהול ואוטומציה של פיתוח וdeployment. אפשר להגיד שזה תת תחום אפילו. פה יש יותר דגש על הdeployment והניהול. יש לנו source of truth שזה הGit repository server גם מבחינת הקוד וגם מבחינת קבצי הקונפיגורציה. אנחנו תלויים בGit לאוטומציה והשינויים הם על ידי לעשות pushים. כלי GitOpsי בודק את הrepository לשינויים ומפעיל אותם על הסביבה. מוודא שמה שמופיע שם נשאר נכון ומתקן אחרת. מי אחד מהכלים האלו? ArgoCD! אפשר להוריד אותו עם helm. הוא יודע לעבוד גם עם helm charts. אפשר שהוא יעשה את הפעולה ביחס למה שבrepo באופן אוטומטי או באופן ידני, דיפולטית ידני. אפשר לשנות. argocd app set ואז --sync--policy עם הסוג policy. זה תלוי אפליקציה. באופן דיפולטי אין auto pruning אבל אפשר להדליק. יש פעולות argocd app שעושים על אפליקציה. לדוגמה רשימה של כל האפליקציות, להשיג מידע על אפליקציה, עם create אפשר ליצור אחת בעזרת repo, השרת שבו הוא יהיה והnamespace. אפשר גם להוסיף source. הגישה של Iac אומרת להגדיר את הסביבה שלך לפי קוד. שפעולות סביבתיות של להגדיר דברים ומשאבים יקרו דרך קוד באופן אוטומטי ויחסכו לנו את העבודה. דוגמה לכלי כזה זה Terraform. אם אני רוצה ליצור AWS virtual machine זה בקוד. אפשר להריץ terraform plan וזה יציג לי איזה שינויים יקרו על מנת לממש את זה. לאחר מכן אפשר להפעיל את זה עם apply. 

---


### Skila Questions

1. Give a dry defintion for openshift

פלטפורמה שבנויה מעל Kubernetes שמנגישה מוצר DevOps מוכן.
2. How is the leader chosen in raft election?

מי שמקבל את רוב הקולות נבחר כמנהיג. מבחינת איך קובעים מי יצביע למנהיג, זה first come first serve, אם אני לא מתמודד ומישהו פנה אלי שהוא מתמודד והוא הראשון אז אצביע לו. 

3. By which methods do you choose the number of control plane nodes?

כדאי לפחות שלושה כדי שיהיה לנו quorum בetcd למקרה שאחד נופל. גם מספר אי זוגי כדי שלא יהיה בזבוז. אם מדובר בcluster גדול אז מומלץ אפילו חמישה. 

4. What is a Daemon set?

להריץ pod בצורה שעותקים שלו ירוצו על כל הnodes הזמינים דיפולטים (או חלק מסוים אם נגדיר אחרת). 

5. What is in a Deployment that isn't in a ReplicaSet?

מאפשר version control. אפשר לעשות rolling update, rollback וכו'. יוצר replicasets בשינויים ומטפל בהם בהתאם. 

6. What is the use case for a StatefulSet?

בstatefulset אז יש סדר לתזמון של הpodים. זה יתרון אם האפליקציה שלנו היא כזו שאנחנו רוצים שחלקים יעלו באופן הדרגתי על מנת שהשלב הקודם יסיים טוב ולא יהיו התנגשויות. גם אם אנחנו לא רוצים התנגשויות ואנחנו רוצים חלוקה של הpodים על העבודה, אפשר שכל pod יהיה אחראי על חלק שונה שמזוהה איתו ויהיה לו את הstorage שלו. לדוגמה postgres שיהיה לי כותב אחד וכמה קוראים. מקרים שלslaves יש logים משלהם נגיד. 

7. How is the secret encrypted in the etcd?

הAPI server מחזיק במפתח שאיתו הוא מצפין ומפענח בעת קריאה ושמירה. 

8. Is there a different size limit between a secret and configmap?

לא, לשניהם יש את אותה הגבלת גודל של 1MB. 

9. How does the container obtain the secret from the inside?

דרך environment variable, הsecret מוזכר בהגדרה שלו. 

10. To which state does the pod switch to after it finishes running? Will it get deleted?

עובר לSucceeded. הוא ימחק. 

11. In what status is the pod if it doesn't have enough resources to start running?

הוא נשאר בPending.

12. What is ingress? What is a route? What are the differences?

יש אוסף של חוקים שמכריעים לאן תקשורת מגיעה ומימוש של החוקים האלו. ככה אפשר לדוגמה לעבוד עם IP חיצוני אחד ולפי hostname לקשר לserviceים שונים. יש גם load balancer וhealth check מובנה. בRoute אנחנו מקשרים בין hostname לService בOpenshift, הקישור מתבצע על ידי הrouter שרץ כpod בcluster. מבחינת יכולות הם דומים, בingress צריך לקנפג את הcontroller ובכללי יותר דברים תלויים בcontroller ולכן יש הרבה גמישות אבל כן יותר קונפיגורציה. לעומת זאת בOpenshift זה יותר מונגש שיהיה קל למשתמש אבל מצד שני פחות גמישות. לעומת זאת אם אני עובד עם ingress יש לי פורטביליות אם בא לי פתאום לעזוב את Openshift ולהשתמש במשהו אחר.

13. What is a headless service?

מדובר בservice שאין לו cluster ip. במקום שיהיה IP אחד וload balancing, מקבלים ישירות מDNS את הIP של הpod. 

14. What is a loadbalancer in the context of services?

נוצר load balancer דרך הAPI של הcloud provider עם IP חיצוני. דרכו מתבצע routing לpodים הנכונים. 

15. What is init container?

מדובר בcontainerים שרצים בהתחלה ורק לאחר שהם מסיימים בהצלחה אז השאר רצים. לדוגמה, לחכות שservice יתחיל. 

16. How do I define a storage class?

קובץ yaml, מכיל provisionor, parameters, reclaimpolicy. יש גם שם שבו משתמשים בPVC. הprovision מכיל את הplugin. הreclaim policy הדיפולטי הוא למחוק, אפשר לשנות לretain. 

17. How do the PVs or PVCs look in the yaml?

לדוגמה בpod שלי אני למטה כותב volumes עם השם שלו ואז את השם של הPVC שאני רוצה. מבחינת ליצור את הPVC, יש את הaccessmode, סוג הstorageclass וגודל.

18. How can you give a pod permissions?

אפשר לעשות Rolebinding גם לServiceaccounts בנוסף לusers.

19. What is the alternative to helm in k8s?

יש את nelm שתומך בכל הפעולות של helm ועוד. לדוגמה, לעדכן את הCRDS בזמן upgrade. אפשר להגדיר את הdeployment order יותר לעומק מהhooks שיש בhelm בעזרת גרף. יש פעולות דומות עם resources. יש עבודה עם סודות דיפולטית במקום שצריך להוריד את הsecrets pluginc בhelm.  מה שכן כרגע אין עבודה עם argocd. 

20. What is the name of the templating helm uses?

הinternal templating language של go.

21. Can you split values into different files and does the order of the files matter?

כן אפשר עם הדגל -f. יש חשיבות לסדר, אם משתנה מקבל ערך בכמה קבצים, אז הקובץ האחרון בסדר יקבע. 

22. What are tpl files?

קבצי template שמתמשים בהם בtemplates אחרים. מתעלמים מהתוצאה של הקבצים הללו.

23. How does argo-cd know there was a change in git?

אומרים לargo-cd את שם הbranch או את הsymbolic reference והוא משווה באופן רציף בין מה שיש שם למה שיש בפועל. 

24. What basic objects and statuses exist in argo-cd?

יש אפליקציות שונות וכמו שאמרנו יש סטטוסים כמו sync וoutofsync. יש גם האם הוא healthy. או suspended, progressing, missing, degraded, unknown. יש approject, איחוד של אפליקציות. יש applicationsets שמהווים ממשק לapplications. 

25. What's the difference between refresh and sync?

הפעולה refresh עושה השוואה בין מה שבgit למצב הנוכחי בפועל ומדווחת מה השוני. מעדכנת את מצב הsync של הcluster בהתאם. מתבצע אוטומטית כל 2 דקות. לעומת זאת, sync זו הפעולה שאשכרה מבצעת את העדכון כך שהcluster יהיה מותאם לgit. 
26. What basic configurations are there in argo-cd?

יש ARGOCD_EXEC_TIMEOUT שזה זמן ריצה מקסימלי לפעולות שיוצרות manifest. 
יש ARGOCD_GIT_ATTEMPTS_COUNT שזה מספר הפעמים שינסו פעולת git לפני ויתור. 
יש ARGOCD_HELM_ALLOW_CONCURRENCY שמאפשר מקביליות בhelm template operations. 
יש ARGOCD_CONTROLLER_REPLICAS שיכול להגדיל את מספר הreplicas כדי לחלק את העומס.
יש ARGOCD_K8S_CLIENT_QPS שזה כמה בקשות בשנייה הcontroller שולח לkubernetes API.


### Skila 2 Questions

1. Is the secret encrypted on default in Openshift?

כן בbase64.

2. Can a deployment reach completed? If not, then in what state does it stay?

לא. הdeployment תמיד ירוץ עד שהוא נעצר בכוח. יהיה בrunning.

3. What's a concrete use for a headless service?

נגיד יש לי DB מבוזר ואני שולח את כל פעולות הכתיבה לwriterים אבל אני רוצה לשלוח פעולת read אל node ספציפי שאני רוצה, זה מאפשר לי את הגישה לבחור ולעקוף את הload balancing הדיפולטי בk8s.

4. What happens if you try to delete a linked PVC? Related to finalizer.

הfinalizers הם ערכים בmetadata של resource שמראים איזה פעולות צריכות להתבצע לפני מחיקת המשאב. כשאובייקט עם finalizer נמחק אז מתווסף הtimestamp של המחיקה והוא נהיה read only. לכן הPVC לא ימחק אבל הוא יהיה read only. רק כשכל הפעולות מתבצעות אז מתחילה מחיקה. 

5. How do you give a container system permissions through openshift?


דרך security context constraints. אני מגדיר עבור הdeployment שלי את הserviceaccount שלו ואת הsecurity context שלו שזה הפעולות שהוא רוצה לבצע. הadmin יוצר role ונותן לו security context constraint. עושה binding מהrole אל הserviceaccount. ואז כשמנסים לעשות deploy זה מאפשר רק אם יש עמידה בתנאים של הconstraints.

# Day 2 – Hands-On Labs (Kubernetes & Helm)

### ⚠️ Important

There are **two versions of this exercise**:

- Internal lab (provided by the team)  
- External lab (public platforms)  

👉 **You must ask your mentor which version you are required to complete before starting.**

---

## 🧪 Lab Tasks (External Option)

### Kubernetes Core Practice

👉 Start here:  
- [KillerCoda Kubernetes Labs](https://killercoda.com/kubernetes)

**You must complete the following scenarios:**

- Kubernetes Basics  
- Kubernetes Pods  
- Kubernetes Deployments  

---

### 🎯 Required Skills (Must Demonstrate)

During the labs, you must perform:

- Deploy an application (nginx or similar)  
- Expose it using a Service  
- **Scale the deployment (replicas up/down)**  
- **Perform a Rolling Update (change image/version)**  
- Inspect logs and running pods  

---

### Helm Hands-On Lab

👉 Helm practice:  
- [KillerCoda Helm Labs](https://killercoda.com/helm)

Tasks:

- Install a Helm chart  
- Modify values.yaml  
- Perform upgrade  
- Uninstall release  

---

## 🔄 Alternatives

Assignment: Compare two Kubernetes deployment approaches:

- Helm Charts vs Raw Kubernetes YAML manifests

Deliverable:
- 1–2 sentences comparison  
- Include a real-world use case for each  

Goal:
Understand the trade-offs between templated/package-based deployments and manual resource definitions.

---

## 🎯 User Story & Scenario

Assignment: Describe a real-world Kubernetes deployment using Helm.

Deliverable (2 paragraphs):

- Describe a service (e.g., API) deployed to Kubernetes  
- Explain how deployment is managed using Helm (chart, values.yaml, releases)  
- Describe how Helm helps manage environments (dev/staging/prod) and simplifies updates (e.g., rolling upgrades)  

---

## 🎯 Deliverable

By the end of this module, you should have:

- Completed the assigned labs (internal or external, per mentor decision)  
- Successfully deployed and exposed an application in Kubernetes  
- Demonstrated scaling and rolling updates  
- Used Helm to install and manage an application  
- Demonstrated ability to inspect and debug workloads 
