## Transferobjekte
* UserBean
  * Repräsentiert den Nutzer
  * Beinhaltet getter und setter Methoden
* ChannelBean
  * Repräsentiert den Channel
  * Beinhaltet getter und setter Methoden
* MassageBean
  * Repräsentiert eine Nachricht
  * Beinhaltet getter und setter Methoden

## ListView
* Liste der Channel, in denen sich der Nutzer befindet
* Liste der Teilnehmer, die sich in einem Chat befinden

## DetailView
* Spezifischer Channel
* Profil bearbeiten

## Formulare
* Anmeldeformular, in dem sich der Nutzer ein Profil anlegen kann, um einem Chat beizutreten. Ist der Nutzer nicht angemeldet, muss er sich über das Formular erst registieren, um 

## Model-View-Controller
### Model
* Transferobjekte (UserBean, ChannelBean, MessageBean)
### View
* JSP-Seiten
### Controller
* Dispatcher(-servlet)

## Suchformular/Filter
* Durchsuchen der Channel
* Durchsuchen der Nachrichten

## Nutzen der 3-Schichtenarchitektur
### Presentation Layer
> #### Greift auf Manager zu 
* Beinhaltet den Dispatcher, der einzelne Aktionen verwaltet und an entsprechende Views weitergibt

### Business Logic
> #### Greift auf DAOs zu
* UserManager, implementiert getter, setter und die CRUD-Operationen
* MassegeManager, implementiert getter, setter und die CRUD-Operationen
* ChannelManager, implementiert getter, setter und die CRUD-Operationen

### Data Access Layer
> #### greift auf Transfer-Objekte zu
* UserDAO (Interface), über das User-Objekte gelöscht, geupdated und hinzugefügt werden können
* ChannelDAO (Interface), über das User-Objekte gelöscht, geupdated und hinzugefügt werden können
* Factory, die DAO-Objekte instantiiert und verwaltet, stellt diese dann der Anwendung zur Verfügung
