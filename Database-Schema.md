Patient(
PId: INT
PName: VARCHAR
Id_logged: INT
PEmaIl: VARCHAR
)
Counsellor(
CId : INT
CName: VARCHAR
CEmaIl: VARCHAR
)
AppoIntments(
Schedule: DATETIME
PId: INT
PName: VARCHAR
CId: INT
CName: VARCHAR

)
Match(
PId: INT
PName: VARCHAR
CId: INT
CName: VARCHAR
)
LogInInfo(
UserName: VARCHAR
Email: VARCHAR
Password: VARCHAR
Time
)
Logout(
UserName: VARCHAR
Time)
Payment(
Amount: INT
PaymentStatus: VARCHAR
DueDate: DATETIME
PamentHIstory: VARCHAR)
