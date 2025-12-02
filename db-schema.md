# Car Database

## DB Name: cars
### Entity name: car

### Columns
- id - **BIG** - *UNIQUE AUTOINCREMENT*

- VIN (Vehicle Identification Number - n° di telaio) - **CHAR(17)** - *UNIQUE NOTNULL*

- make - **VARCHAR(10)** - *NULL*

- model - **VARCHAR(25)** - *NULL*

- year - **YEAR** - *NULL*

- horsepower - **INT** - *NOTNULL*

- fuel_type - **VARCHAR(10)** - *NOTNULL*

- number_of_doors - **TINYINT** - *NULL*

- ?number_of_wheels - **TINYINT** - *NULL*

- color - **VARCHAR(15)** - *NULL*

- dimension - **TEXT** - *NOTNULL*

- km_records - **INT** - *NOTNULL*

- price - **FLOAT(7, 2)** - NOT*NULL*

---