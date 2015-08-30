Welcome to the webservices wiki!

What is SMS board?
Users can add new SMS board with keyword other than PV and BC.
Incoming SMS with the specified keyword will be handled by SMS board and be forwarded to a unique web page served by Easy2text.
Incoming SMS will also be forwarded to an email specified in each SMS board keywords.


If I add SMS board, how to access web page for a keyword?
For example you've added SMS board with keyword INFO.
The web page for keyword INFO (referred as SMS board INFO) would be accessible through this url:
http://easy2text.com/index.php?app=webservices&ta=sms_board&keyword=INFO
Other parameter you can use to refine the display:
line : show x line number of rows
bodybgcolor : set body background color
oddbgcolor : set odd row backround color
evenbgcolor : set even row backround color
eg:
http://easy2text.com/index.php?app=webservices&ta=sms_board&keyword=INFO&line=15


Can I retrieve incoming SMS for that a keyword in XML format?
Yes, incoming SMS will be formatted in RSS 0.91, and accessible through this url:
http://easy2text.com/index.php?app=webservices&ta=sms_board&keyword=INFO&type=xml
Other parameter you can use to refine the XML output:
line : show x line number of rows in xml file
eg:
http://easy2text.com/index.php?app=webservices&ta=sms_board&keyword=INFO&type=xml&line=15


How to put that web page on my main website?
Use IFRAME html tag. Customize your IFRAME to match your main website look and feel.
eg:

Note: other solution may be available.


HOW TO SEND KEYWORDS
For example you've added SMS board with keyword INFO. you should send messages to our number +447860034008 with prefix ESMS
for example ESMS INFO MESSAGE
note: if you wish to have a receive messages without adding prefix ESMS contact us to purchase an assigned number.


How to use SMS poll system?
Add new poll or list/edit/delete it. Write down poll keyword and each choice keyword you have defined.
Tell voters to send SMS to EASY2TEXT SMS gateway mobile number (+447860034008) with format:
ESMS[POLL KEYWORD] [CHOICE KEYWORD]
eg:
ESMS food chicken
press 3


How to show results of SMS poll in other website?
For example polling with keyword PRES
Webpage for poll named PRES would be accessible through this url:
http://easy2text.com/index.php?app=webservices&ta=sms_poll&keyword=PRES
Other parameter you can use:
bodybgcolor : set body background color
refresh=yes : check latest incoming sms and refresh webpage output
Use IFRAME html tag.
for example:


note: if you wish to have a receive messages without adding prefix ESMS contact us to purchase an assigned number.


What is SMS quiz system?
users can add quiz keywords, questions and answers, and define message reply for participants.
Once a participant send message with quiz keyword and quiz answer
keyword, system will reply with a message to tell participant
whether the answer is correct or incorrect.


How to use SMS quiz system?
Add new quiz or list/edit/delete it. Write down quiz keyword, quiz
question, quiz answer and message to participants for correct and incorrect message.
Tell participants to send SMS to easy2text mobile number() with format:
ESMS [QUIZ KEYWORD] [ANSWER KEYWORD]
eg:
ESMS soccer germany

note: if you wish to have a receive messages without adding prefix ESMS contact us to purchase an assigned number.


What is SMS subscribe system?
Users can add SMS keyword which people can subscribe to.
Once a number subscribed, users can send message to all
subscribed number at once.


How to use SMS subscribe system?
Add new subscribe or list/edit/delete it. Write down subscribe
keyword, subscribe message, and unsubscribe message.
When a number has subscribed, the system will automatically send
a subscription message.
Add message to each subscribe keyword, this message will be sent to all subscribed numbers.
Tell people to send SMS to Easy2text gateway mobile number (+447860034008) with format:
ESMS [SUBSCRIBE KEYWORD] [INSTRUCTION]
eg:
ESMS PRAYER JOIN
ESMS FOOTBALL SUBSCRIBE
ESMS ELITECLUBE JOIN
ESMS BISPLAN ACTIVATE

note: if you wish to have a receive messages without adding prefix ESMS contact us to purchase an assigned number.
