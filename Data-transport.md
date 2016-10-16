#Conveyer Data.#

For transport data special class **Class RunnerData** is designed.
It has 3 **final public** fields:
* **int code**    indicate 'purpose' of carried data.
* **byte[] data** represents application data serialized into byte array,
* **byte[] aux**  system (framework level) information.

Constructors:
* **RunnerData(int code)**                           - creates transport object with given code and null data.
* **RunnerData(byte[] data)**                        - creates transport object with zero code and given data.
* **RunnerData(int code, byte[] data)**              - creates transport object with given code and data.
* **RunnerData(int code, byte[] data, byte[] aux)**  - creates transport object with given code, data, and aux data.

Final fields with public access seems be a good data design.
