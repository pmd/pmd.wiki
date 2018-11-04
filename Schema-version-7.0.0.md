## Rule element

Current schema excerpt:

```xml
 <xs:complexType name="rule">
    <xs:sequence>
      <xs:element name="description" type="xs:string" minOccurs="0" maxOccurs="1" />
      <xs:element name="priority" type="xs:int" default="5" minOccurs="0" maxOccurs="1"/>
      <xs:element name="properties" type="properties" minOccurs="0" maxOccurs="1" />
      <xs:element name="exclude" type="exclude" minOccurs="0" maxOccurs="unbounded" />
      <xs:element name="example" type="xs:string" minOccurs="0" maxOccurs="unbounded" />
    </xs:sequence>
    <xs:attribute name="language" type="xs:string" use="optional" />
    <xs:attribute name="minimumLanguageVersion" type="xs:string" use="optional" />
    <xs:attribute name="maximumLanguageVersion" type="xs:string" use="optional" />
    <xs:attribute name="name" type="xs:ID" use="optional" />
    <xs:attribute name="since" type="xs:string" use="optional" />
    <xs:attribute name="ref" type="xs:string" use="optional" />
    <xs:attribute name="message" type="xs:string" use="optional" />
    <xs:attribute name="externalInfoUrl" type="xs:string" use="optional" />
    <xs:attribute name="class" type="xs:NMTOKEN" use="optional" />
    <xs:attribute name="dfa" type="xs:boolean" use="optional" />  <!-- rule uses dataflow analysis -->
    <xs:attribute name="typeResolution" type="xs:boolean" default="false" use="optional" />
    <xs:attribute name="deprecated" type="xs:boolean" default="false" use="optional" />
  </xs:complexType>
```

There are 17 attributes and elements here; they're all optional


I can find 4 different use cases which require different sets of attributes:


Key: 
* :x: Prohibited
* :full_moon: Required
* :cyclone: Optional
* Question mark: I don't really know how it should behave. For most of those in the 4th column I'm leaning towards prohibited, because it overrides on all the rules some things that should normally be thought on a per-rule basis. Do you have an idea?


|                        	| Java rule def  	| XPath rule def   	| Single rule reference 	| Whole ruleset reference 	|
|------------------------	|----------------	|------------------	|-----------------------	|-------------------------	|
| priority               	| :cyclone:        	| :cyclone:        	| :cyclone:              	| ?                       	|
| minimumLanguageVersion 	| :cyclone:        	| :cyclone:        	| :x:                     	| ?                       	|
| maximumLanguageVersion 	| :cyclone:        	| :cyclone:       	| :x:                     	| ?                       	|
| since                  	| :cyclone:       	| :cyclone:       	| :cyclone:              	| ?                       	|
| externalInfoUrl        	| :cyclone:        	| :cyclone:        	| :cyclone:              	| ??                      	|
| deprecated             	| :cyclone:        	| :cyclone:        	| :cyclone:              	| :cyclone:                  |
| language               	| ? (1)         	| :full_moon:      	| :x:             	        | :x:                      	|
| name                   	| :full_moon:       | :full_moon:      	| :cyclone:              	| :x:                      	|
| ref                    	| :x:            	| :x:           	| :full_moon:              	| :full_moon:               |
| message                	| :cyclone:        	| :full_moon:      	| :cyclone:              	| :x:                   	|
| class                  	| :full_moon:       | :x: (2)          	| :x:             	        | :x:                   	|
| dfa (3)                 	| :cyclone:        	| :cyclone:         | :x:             	        | :x:                   	|
| typeResolution (3)       	| :cyclone:        	| :cyclone:        	| :x:             	        | :x:                   	|
| description            	| :full_moon:       | :full_moon:      	| :cyclone:              	| :x:               	    |
| exclude                	| :x:      	        | :x:              	| :x:             	        | :cyclone:                	|
| example                	| :cyclone:        	| :cyclone:        	| :cyclone:              	| :x:                   	|
| properties             	| Only overrides 	| Definitions+overrides (4)| Only overrides        	| :x:                   	|

(1) language is currently optional for Java rules, since some superclasses like AbstractJavaRule declare the language in java.
    I think it may be good to choose one strategy, but not have both at the same time, that is, either require the attribute or 
    prohibit it. 
   
(2) If XPath rules don't declare their class explicitly, we can e.g. choose an implementation by language

(3) I think dfa and typeresolution attributes should be dropped from the schema. 
    Ideally we'd use annotations in java rules and detect dependencies automatically for XPath.
    We could put that on the plan.

(4) XPath rule defs may assign a value to a property available on all rules, e.g. codeclimate multipliers for Apex, or violationSupress___

I think each of these use cases could use a separate element.


### Cosmetic, free changes

* `priority` is turned into an attribute for consistency
* `deprecated` is turned into an element. This can allow adding additional metadata, e.g.
specifying the replacement rule.
* `example` elements are wrapped into an `examples` element for consistency with properties.


### XPath rules

XPath rules could use some syntactic sugar / tighter validation.
* The xpath property is always required, it could become an element
* The class is always XPathRule (or ApexXPathRule), we could make that implicit and forbid the attribute.
  I think we should let each language plug in its implementation transparently for the user.
* On XPath rule declarations properties cannot be overriden, except for violationSuppressXPath and -Regex.
  XPath declarations are also the only place where it makes sense to declare properties in the XML. In all other 
  places (references, java rules), the properties can never be used. This should be enforced by the schema.
* If we update to [Saxon HE](http://saxon.sourceforge.net/#F9.9HE), the available XPath versions will be 2.0 and 3.1.
  I think it may be ok to only support a single version to reduce the pain. Wdyt? and do we include a version attribute for the XPath?



```xml

    <xpath-rule name="Name"
                language="apex"
                message="string">
        <description>
            A description
        </description>
        
        <xpath><![CDATA[
        
            //ClassOrInterfaceDeclaration
              [@Abstract='true' and @Interface='false']
        
        ]]>xpath>
        
        <properties>
            <!-- Property definitions -->
        </properties>
        
        <examples>
            <example>string</example>
        </examples>
    </xpath-rule>
```

## Properties

Current schema excerpt:

```xml
 <xs:complexType name="property">
    <xs:sequence>
      <xs:element name="value" type="xs:string" minOccurs="0" maxOccurs="1" />
    </xs:sequence>
    <xs:attribute name="name" type="xs:NMTOKEN" use="required" />
    <xs:attribute name="value" type="xs:string" use="optional" />
    <xs:attribute name="description" type="xs:string" use="optional" />
    <xs:attribute name="type" type="xs:string" use="optional" />
    <xs:attribute name="delimiter" type="xs:string" use="optional" />
    <xs:attribute name="min" type="xs:string" use="optional" />
    <xs:attribute name="max" type="xs:string" use="optional" />
  </xs:complexType>
```

### Property values

For now, there are two different syntaxes to give a value to a property:
  * The "value" attribute
  * The "value" child element

But there is no dedicated syntax for multi-valued properties, instead, we use a string delimiter,
which makes parsing hard to predict (eg when the delimiter has to be part of one value, or when 
representing the empty sequence), and some multi-value property types impossible to represent 
(eg a multi-value RegexProperty).
 
 
I think we should support lists as first-class citizens, and drop all delimiter logic from the PropertyDescriptors.

e.g.

```xml
<!-- A string property. -->
<property name="foo" >
  <value>hello world</value>
</property>

<!-- A string multi property. -->
<property name="foo" >
  <seq>
    <item>hello world</item>
    <item> world</item>
    <item>hello</item>
  </seq>
</property>
```

Whatever the actual syntax, having the first child of the property tag represents the whole value 
is important to keep the parser simple and extensible. 
* We can have a schema validation for the contents of the "seq" and "value" element. 
* Different names (here "seq" and "value") could address different value parsers, so we could add some new syntaxes without breaking the old ones. E.g. we could have a syntax for maps:
```xml
  <map>
    <key>hello world</key>
    <key2> world</key2>
  </map>
```

or for an arbitrary bean:
```xml
  <bean>
    <foo>
      <field1>hello world</field1>
    </foo>
  </bean>
```


We could even represent the null value with `<null/>`, since it doesn't have a consistent representation 
in our current framework. I think we're better off explicitly banning the null value from the framework though.
IIRC the logic to find the value of a property uses a map and would fail on the null value anyway, though this is not documented.

### Property definitions

Property definitions use the same element as property overriding for now. This should be avoided,
since
* The two use cases don't use the same set of attribute/child tags
* The two use cases don't occur in the same contexts


I actually see three use cases:

|                    	| Property overriding 	| Normal property def 	| Blank property def 	|
|--------------------	|---------------------	|---------------------	|--------------------	|
| name               	| :full_moon:         	| :full_moon:         	| :full_moon:        	|
| value (or default) 	| :full_moon:         	| :full_moon:         	| :x:                	|
| type               	| :x:                 	| :full_moon:         	| :full_moon:        	|
| description        	| :x:                 	| :full_moon:         	| :full_moon:        	|

The third one is not implemented in PMD for now. A blank property has no default value and requires
to be overridden by the user, else a config error is reported. This is described [here](https://github.com/pmd/pmd/wiki/Property-framework-7-0-0#blank-properties)

* The three would their own element, e.g. `property`, `property-def`, and `blank-property-def`.
* As noted previously, property definitions may only occur in the properties section of an XPath rule.
* The `delimiter` attribute is not needed anymore since we have dedicated syntax for lists
* The `min` and `max` attributes are removed with no immediate replacement. We could in the future use 
  a more extensible syntax once the validator framework is firmly in place.
* Since the amount of things needed to build a property is fixed (a value, description, name and type),
  we can remove the overengineered PropertyDescriptorField solution and simplify greatly the properties 
  framework.
* Should we add a `uiOrder` attribute? I don't see a compelling reason why not 
  
Examples:

```xml
 <property-def name="strings" type="List[String]" description="strings">
     <default>
         <!-- The empty sequence -->
         <seq/>
     </default>
 </property-def>
```

Note that I add a `default` intermediary element, so that if we add some
 other configurable things (e.g. validators) to property defs, we may add it as a child.

```xml 
<!-- "default" is forbidden for this one -->
 <blank-property-def name="s" type="Integer" description="a description" />

<!-- Classic property overriding --> 
<property name="foo" >
  <value>hello world</value>
</property>
```
