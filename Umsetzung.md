### Transferobjekte
* UserBean
  * Repräsentiert den Nutzer
  * Beinhaltet getter und setter Methoden
* ChannelBean
  * Repräsentiert den Chatraum
  * Beinhaltet getter und setter Methoden
* MassageBean
  * Repräsentiert eine Nachricht
  * Beinhaltet getter und setter Methoden

### ListView
* Liste der Chaträume, in denen sich der Nutzer befindet
* Liste der Teilnehmer, die sich in einem Chat befinden

### DetailView
* Spezifischer Chat
* Profil bearbeiten

### Formulare
* Anmeldeformular, in dem sich der Nutzer ein Profil anlegen kann, um einem Chat beizutreten. Ist der Nutzer nicht angemeldet, muss er sich über das Formular erst registieren, um 

### Model-View-Controller

### Suchformular/Filter
* Durchsuchen der Chats
* Durchsuchen der Nachrichten

### Nutzen der 3-Schichtenarchitektur
## Presentation Layer
  * Beinhaltet den Dispatcher, der einzelne Aktionen verwaltet und an entsprechende Views weitergibt
## Business Logic
  * UserManager, implementiert getter, setter und die CRUD-Operationen
  * MassegeManager, implementiert getter, setter und die CRUD-Operationen
  * ChannelManager, implementiert getter, setter und die CRUD-Operationen

## Data Access Layer
  * User Interface, über das User-Objekte gelöscht, geupdated und hinzugefügt werden können
 * Channel Interface, über das User-Objekte gelöscht, geupdated und hinzugefügt werden können
  * Factory, über die auf Objekte zugegriffen werden kann



###