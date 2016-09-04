# Python development

## Get version
```
import pymsiecf

pymsiecf.get_version()
```

## Open file
```
import pymsiecf


msiecf_file = pymsiecf.file()

msiecf_file.open("index.dat")

msiecf_file.close()
```

The explicit call to msiecf_file.close() is not required.

## Open file using a file-like object
```
import pymsiecf


file_object = open("index.dat", "rb")

msiecf_file = pymsiecf.file()

msiecf_file.open_file_object(file_object)

msiecf_file.close()
```

The explicit call to msiecf_file.close() is not required.

## Also see
```
import pymsiecf

help(pymsiecf)
help(pymsiecf.file)
```

