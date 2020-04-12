* Added a global variable ``out_of_memory`` to **bman.c**
* On start, ``out_of_memory`` is initialized to ``false``.
* If a ``malloc()`` fails, then ``out_of_memory`` is set to ``true``.
* When the user try to save a check is done.
```python
  if out_of_memory is true :
      print "The editor ran out of memory! You want to save anyway?"
```
* Once ``out_of_memory`` is ``true``, it stays ``true`` (you have to restart).

* ``malloc()`` is used in
  * **bman.c**
    * add_rec()
  * **buffer.c**
    * buf_insert()   chiamato in bman via b_insert()
    * buf_replace()  chiamato in bman via b_replace()
  * **lib.c**
    * ckalloc()      non usato da bman
  * **yank.c**
    * do_yank()      non usato da bman
