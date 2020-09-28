### Q. Why PC application is a single source of truth?
What does a single source of truth mean? Well, if you say without desktop application there will be no establishment of licensing or connection to the online database i.e synchronization between devices. Why so? It is because of the same fact that there can be multiple Android devices connected to only one PC instance.

What you see is XClipper desktop is responsible for sharing database connectivity details to an Android device (through QR code) & this is possible by initially setting the connection from XClipper desktop, the inverse is not possible. This is the reason why the Android application is not activated but the PC application does! It can be only activated by enabling synchronization to an instance of XClipper desktop which is activated.

Also, if you notice most of the major database related operations like removing multiple devices, setting the required database configuration can only be done from a PC application. Having done this through a mobile app won't make any sense!

You can assume that the XClipper desktop is like a dashboard app.

### Q. Why do I need to create my firebase database?
TL;DR. The answer is very simple, a lot of time we tend to ignore our clipboard data like what we copy or save. Sometimes we save private data (like password, bank details, card numbers etc.) to the clipboard without knowing & these clipboard manager applications save them. Also, if any type of synchronization is enabled they will upload these data to their servers.

No matter what they say that "they don't sell or spy your data" we can't confirm it. Now imagine you accidentally leak your Gmail account password through clipboard and that triggers such application to save it to their online database, they can then do whatever they want without you being aware of! Obviously, nobody wants any third party company to know their password.

Since firebase (which is a Google product) offers a free online storage for everyone, why not use it? You can then control your data and XClipper will provide a bridge between your clipboard data and this database.

### Q. Why not using Firestore instead of Real-time database?
I get these question a lot but people need to understand that there are difference between these two database and none of them is an old technology otherwise Google would've just deprecate it (just like they did to Picaso 😢).

Anyway eventhough Firestore is a great choice to save data into documents it's not fit for saving clipboard data. Why? Well here is the thing Firestore has certain [quota limitations](https://firebase.google.com/docs/firestore/quotas#free-quota) for free plan. Since they have limit of read/write it is not fit for clipboard activity.

Imagine how many times you copy something to your clipboard while working on a PC or on a mobile device and if you happen to be a programmer CTRL + C & CTRL + V is your to go thing. For such case limitation on read/write is not something anyone wanted.

This is the main reason I moved to real-time database!