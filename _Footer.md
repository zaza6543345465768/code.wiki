Previous Row = CALCULATE([Max Time],OFFSET(-1,ALL('PeopleData'),ORDERBY('PeopleData'[value],ASC)))

OFFSET's Relation parameter may have duplicate rows. This is not allowed.