#Conveyer Data.#

For transport data special class **Class RunnerData** is designed.
It has 3 *final public* fields:
* **int code**    indicate 'purpose' of carried data.
* **byte[] data** represents application data serialized into byte array,
* **byte[] aux**  system (framework level) information.

Constructors:
* RunnerData(int) - creates transpirt object with given code and inulli data.

Final fields with public access seems be a good data design.
