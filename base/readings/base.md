# Base Things

### ONE NAME FOR ONE THING. What many packages speak of is declared here once: a person, an organization, a country, a
### state, a vehicle. A package that needs one depends on this library and says its own facts of it. It may name a kind of one (`Member State is a
### subtype of Country`), and it declares none of these names again. Two packages that both declared a name, each its own
### way, could not be used together, or would keep two records of one thing.
### Each has the meaning that schema.org gives a type of the same name, which is named beside it. schema.org doesn't say what
### tells two of a type apart, so that is said here.

## Domain Metadata

Domain 'base' has Description 'The things that many packages speak of, each declared once: a person, an organization, a country, a state, a vehicle, and what identifies each.'.

## Value Types

Person Id is a value type.
  The data type of Person Id is text.
Slug is a value type.
  The data type of Slug is text.
Country Code is a value type.
  The data type of Country Code is text.
State Code is a value type.
  The data type of State Code is text.
VIN is a value type.
  The data type of VIN is text.

## Entity Types

### A person (https://schema.org/Person). A name doesn't identify one, since two people can share it, so whoever keeps a
### record of people gives each an id. The name is a fact, said as `Person 'p-1' has Name 'Ann Smith'`.
Person(.Person Id) is an entity type.

### A company, an agency, a school, a club (https://schema.org/Organization), by a short name of its own, which stays when the
### organization is renamed. Its name is a fact.
Organization(.Slug) is an entity type.

### A country (https://schema.org/Country), by its two letters in ISO 3166-1, as 'US' and 'DE'.
Country(.Country Code) is an entity type.

### A state of the United States or a province of Canada, a part of its country (https://schema.org/State), by the two letters
### that the post uses for it, as 'TX'. The letters of those two countries never clash. Another country's may: Western Australia is
### 'WA' too, so a state of a third country needs its country in the code, as ISO 3166-2 has it ('AU-WA').
### It is no country: 'DE' is the State of Delaware and the Country of Germany, and there is a Georgia of either kind.
State(.State Code) is an entity type.

### A vehicle (https://schema.org/Vehicle), by the number that its maker gave it. A model, a listing or a description of a
### vehicle is another thing, with a name of its own.
Vehicle(.VIN) is an entity type.

## Fact Types

Person has Name.
  Each Person has at most one Name.
Country has Name.
  Each Country has at most one Name.
  For each Name, at most one Country has that Name.
State has Name.
  Each State has at most one Name.
State is part of Country.
  Each State is part of at most one Country.
For each Country and Name, at most one State is part of that Country and has that Name.

## Instance Facts

Country 'US' has Name 'United States'.
State 'AL' has Name 'Alabama'.
State 'AL' is part of Country 'US'.
State 'AK' has Name 'Alaska'.
State 'AK' is part of Country 'US'.
State 'AZ' has Name 'Arizona'.
State 'AZ' is part of Country 'US'.
State 'AR' has Name 'Arkansas'.
State 'AR' is part of Country 'US'.
State 'CA' has Name 'California'.
State 'CA' is part of Country 'US'.
State 'CO' has Name 'Colorado'.
State 'CO' is part of Country 'US'.
State 'CT' has Name 'Connecticut'.
State 'CT' is part of Country 'US'.
State 'DE' has Name 'Delaware'.
State 'DE' is part of Country 'US'.
State 'FL' has Name 'Florida'.
State 'FL' is part of Country 'US'.
State 'GA' has Name 'Georgia'.
State 'GA' is part of Country 'US'.
State 'HI' has Name 'Hawaii'.
State 'HI' is part of Country 'US'.
State 'ID' has Name 'Idaho'.
State 'ID' is part of Country 'US'.
State 'IL' has Name 'Illinois'.
State 'IL' is part of Country 'US'.
State 'IN' has Name 'Indiana'.
State 'IN' is part of Country 'US'.
State 'IA' has Name 'Iowa'.
State 'IA' is part of Country 'US'.
State 'KS' has Name 'Kansas'.
State 'KS' is part of Country 'US'.
State 'KY' has Name 'Kentucky'.
State 'KY' is part of Country 'US'.
State 'LA' has Name 'Louisiana'.
State 'LA' is part of Country 'US'.
State 'ME' has Name 'Maine'.
State 'ME' is part of Country 'US'.
State 'MD' has Name 'Maryland'.
State 'MD' is part of Country 'US'.
State 'MA' has Name 'Massachusetts'.
State 'MA' is part of Country 'US'.
State 'MI' has Name 'Michigan'.
State 'MI' is part of Country 'US'.
State 'MN' has Name 'Minnesota'.
State 'MN' is part of Country 'US'.
State 'MS' has Name 'Mississippi'.
State 'MS' is part of Country 'US'.
State 'MO' has Name 'Missouri'.
State 'MO' is part of Country 'US'.
State 'MT' has Name 'Montana'.
State 'MT' is part of Country 'US'.
State 'NE' has Name 'Nebraska'.
State 'NE' is part of Country 'US'.
State 'NV' has Name 'Nevada'.
State 'NV' is part of Country 'US'.
State 'NH' has Name 'New Hampshire'.
State 'NH' is part of Country 'US'.
State 'NJ' has Name 'New Jersey'.
State 'NJ' is part of Country 'US'.
State 'NM' has Name 'New Mexico'.
State 'NM' is part of Country 'US'.
State 'NY' has Name 'New York'.
State 'NY' is part of Country 'US'.
State 'NC' has Name 'North Carolina'.
State 'NC' is part of Country 'US'.
State 'ND' has Name 'North Dakota'.
State 'ND' is part of Country 'US'.
State 'OH' has Name 'Ohio'.
State 'OH' is part of Country 'US'.
State 'OK' has Name 'Oklahoma'.
State 'OK' is part of Country 'US'.
State 'OR' has Name 'Oregon'.
State 'OR' is part of Country 'US'.
State 'PA' has Name 'Pennsylvania'.
State 'PA' is part of Country 'US'.
State 'RI' has Name 'Rhode Island'.
State 'RI' is part of Country 'US'.
State 'SC' has Name 'South Carolina'.
State 'SC' is part of Country 'US'.
State 'SD' has Name 'South Dakota'.
State 'SD' is part of Country 'US'.
State 'TN' has Name 'Tennessee'.
State 'TN' is part of Country 'US'.
State 'TX' has Name 'Texas'.
State 'TX' is part of Country 'US'.
State 'UT' has Name 'Utah'.
State 'UT' is part of Country 'US'.
State 'VT' has Name 'Vermont'.
State 'VT' is part of Country 'US'.
State 'VA' has Name 'Virginia'.
State 'VA' is part of Country 'US'.
State 'WA' has Name 'Washington'.
State 'WA' is part of Country 'US'.
State 'WV' has Name 'West Virginia'.
State 'WV' is part of Country 'US'.
State 'WI' has Name 'Wisconsin'.
State 'WI' is part of Country 'US'.
State 'WY' has Name 'Wyoming'.
State 'WY' is part of Country 'US'.
State 'DC' has Name 'District of Columbia'.
State 'DC' is part of Country 'US'.
