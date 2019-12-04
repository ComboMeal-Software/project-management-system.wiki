Проекты – обязательные и по желанию.
Проекты:
Система выводит список потенциальных участников проекта, подходящим по умениям и свободному времени, первыми выводятся ребята, подходящие по предметной области проекта, содержащий краткую информацию о ребятах.
Система выводит список проектов, которые подходят челу, который его запрашивает, содержащий краткую информацию о проектах.
Обязательные:
Руководитель проекта получает список потенциальных подходящих участников проекта, выбирает из него ребят по номерам, они записываются в проект обязательно, им приходят уведомления.
Ребята получают список проектов, которые им подходят, выбирают проекты, проекту приходят уведомления.

По желанию:
Руководитель проекта получает список потенциальных подходящих участников проекта, выбирает из него ребят по номерам, им приходят приглашения (можно принять или отклонить).
Ребята получают список проектов, которые им подходят, выбирают проекты, проекту приходят заявки (проект может принять или отклонить).
Система поиска подходящих кандидатов/проектов*
Уведомления*
Вывод списков*
База данных*
Система оценок*
StatusIndicator:
- statuses: string array
- indicator: unsigned char
+ StatusIndicator()
+ ~StatusIndicator()
+ increment()
+ setStatus(char)
+ getStatus() : string
DeadlineManager:
- day: unsigned char
- month: unsigned char
- year: unsigned short
+ DeadlineManager(date: string)
+ ~DeadlineManager()
+ setDeadline(string)
+ getDeadline() : string
Project:
# name: string
# objective: string
# tasks: string
# status: StatusIndicator*
# deadline: DeadlineManager*
# studyField: string
# Prerequisites: string vector
# initiator: User*
# client: User*
# manager: User*
# participants: map<string, User*>
+ setStatus(status: string)
+ getStatus(): string
+ setClient(&client: User)
+ setManager(&client: User)
+ findParticipants() = 0
+ setDeadline(deadline: string)
+ setName(name: string)
+ setObjective(objective: string)
+ setTasks(tasks: string)
+ setStudyField(studyField: string)
+ addPrerequisites(prerequisites: string)
+ ~Project()
+ operator<< (&out: ostream, &project: const Project): ostream&

MandatoryProject:
- addParticipant(&client: User)
+ MandatoryProject(&initiator: User, name: string, objective: string, tasks: string, studyField: string, deadline: string, prerequisites: string)
+ ~MandatoryProject()
OptionalProject:
- addParticipant(&client: User)
+ OptionalProject(&initiator: User, name: string, objective: string, tasks: string, studyField: string, deadline: string, prerequisites: string)
+ ~OptionalProject()
