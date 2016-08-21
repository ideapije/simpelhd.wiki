## Welcome to the simpelhd wiki!
### This document created to  lead how to deploy this application

application/core/Pusat_Controller.php
***
``class Pusat_controller extends CI_Controller{``
  ``function speak($word=''){``
      ``return (empty($word))? 'silent' : $word;``
  ``}``
``}``

***
application/libraries/People.php
***
``class People extends Pusat_controller{``
   ``function greeting($name=''){``
        ``(empty($name))? $statement ='Hello, Anonymous' : $statement='Hello, '.$name;  ``
        ``return $this->speak($statement);``
   ``}``
``}``

***
application/controller/Welcome.php
***
``class Welcome extends People{``
    ``function index(){``
        ``echo $this->greeting('sweetheart');``
    ``}``
``}``
