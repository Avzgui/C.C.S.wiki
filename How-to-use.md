### How the environment was created ?

The environment is a dynamical matrix of infrastructures, who could be roads or intersections. And those infrastructures are also defined by a matrix of cells. So the environnement is a matrix of cells, but not directly.

#### XML Initialisation

The model class has a method used to load an environment (or rather a roads network) from a XML file who respect the DTD below.

```DTD
<?xml version="1.0" encoding="UTF-8"?>

<!-- Elements' definition -->
<!ELEMENT network (intersection|road)+>
<!ELEMENT intersection (indonesian, cardinal, cardinal, cardinal, cardinal)>
<!ELEMENT road (cardinal, cardinal)>
<!ELEMENT indonesian (#PCDATA)>
<!ELEMENT cardinal (flow, flow)>
<!ELEMENT flow (ways, size)>
<!ELEMENT size (#PCDATA)>
<!ELEMENT ways (#PCDATA)>

<!-- Elements' attributes -->
<!ATTLIST intersection 
    x CDATA #REQUIRED
    y CDATA #REQUIRED
>

<!ATTLIST road 
    x CDATA #REQUIRED
    y CDATA #REQUIRED
>

<!ATTLIST cardinal 
    type (north|east|south|west) #REQUIRED
>

<!ATTLIST flow 
    type (in|out) #REQUIRED
>

```

#### Intersection Creation

An

![An agent's layered design pattern](http://avzgui.github.io/C.C.S/images/intersection.png?width=100)
