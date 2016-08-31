# Healthprofile Storage Service
The Healthprofile Storage Service stores information about people and their healthprofile measures. The healthprofile can store an arbitrary number of measures for each person. A measure can store any value that fits into a Double.

## WSDL location  
``` https://isdemm-hpstorage-service.herokuapp.com?wsdl ```  

# Objects

## Person
The *Person* object stores the following information about a single person:
* id: an unique id assigned by the database
* sex: *f* for female, *m* for male
* firstname: the firstname of the person
* lastname: the lastname of the person
* birthdate: the birthdate of the person
```
<complexType name="person">
    <sequence>
        <element name="sex" type="unsignedShort"/>
        <element name="firstname" type="string"/>
        <element name="lastname" type="string"/>
        <element name="birthdate" type="dateTime"/>
    </sequence>
    <attribute name="id" type="int"/>
</complexType>
```
## Measure
* id: an unique id assigned by the database
* type: what is this measure about (for example height, weight)
* unit: the unit of measurement (for example cm, kg). It can be empty, if no unit of measurement is desired.
* value: the value of the meausure
* created: the date when the measure has been created

```
<complexType name="measure">
    <sequence>
        <element name="id" type="int"/>
        <element name="type" type="string"/>
        <element name="unit" type="string"/>
        <element name="value" type="double"/>
        <element name="created" type="dateTime"/>
    </sequence>
</complexType>
```  

# Methods
``` Integer createPerson(Person p) ```   
Stores a new person in the database. If the person has an id, the corresponding person is updated.  

``` Person getPersonById(Integer id) ```   
Retrieves the person with the specified id.  

``` List<Measure> getHealthProfile(Integer person_id) ```   
Retrieves the most recent measures of the person identified by *person_id*.  

``` Measure getMeasure(Integer person_id, String measuretype)	 ```   
Retrieves the most recent measure of the specified *measuretype* of the person identified by *person_id*.  

``` addMeasureToHealthprofile(Person p, Measure m) ```   
Adds a new measure *m* to the healthprofile of the person *p*. If an old measure exists, the old measure is archived.

``` Measure updateMeasure(Measure m) ```   
Updates the measure *m*. The existing measure is not replaced in the healthprofile and therefore not archived.  

``` List<Measure> getMeasureHistory(Integer  person_id, String measuretype, Calendar from, Calendar to) ```   
Retrieves all measures of the specified *measuretype* of the person identified by *person_id* in the period of time limited by the parameters *from* and *to*.