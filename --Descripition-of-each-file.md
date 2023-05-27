Easyjob: This class aggregates all the dictionaries with the information collected in the previous classes. With this information, it implements methods to manage functions such as listing an employee or a firm, checking in dictionaries that there is no user before creating a new one, or showing a user’s data providing it in a listed manner for usage in the interface.

Interface: This class manages the entire graphic component of the web. It defines functions for creating new windows, each of which presents a different design. In this class mainly the functions are implemented through the buttons. 

Perfil: In this lesson you will be the father of our inheritance, whose “children” will be company and employee. We utilize this class since we identify attributes shared between them two.  

Empleado: This class is the inheritance of the Profile class, we discover the attributes of an employee (usuario, nombre, apellido,...). This class will use it to enter the space used and be able to perform the tasks that include it. 

Empresa: this class is the inheritance of the Profile class, we find the attributes of an employee (user, name, place,...), as well as the methods of adding offer and viewing offer. 

Oferta: we discover in this class the qualities of the offer, such as name, place, task, etc. We will use this class to generate instances and save them in lists. Then this will help us to be able to relate the classifications of company and employee. 

Utilidades: this class will facilitate the reading of CSV, both for corporations and employees. 

Executer: this code is important for launching the classes and to display the design of the web and interact with it. It is gonna be the only part has to give 'run'.