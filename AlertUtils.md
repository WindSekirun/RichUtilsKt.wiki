# AlertUtils contains Dialog, Toasts.

## Methods

### Toast
```Kotlin
toast(message = "", [length = Toast.LENGTH_SHORT])
```

Display Toast instantly.
* message: String, Int(StringRes) - to display
* length: Int - Toast.LENGTH_SHORT(default) / Toast.LENGTH_LONG

### alert
```Kotlin
alert([title = ""], message = "", [positiveButton = ""], [callback: Unit()])
```

Display AlertDialog instantly
* title: String
* message: String
* positiveButton: String - default is android.R.string.ok 
* callback: Unit

### confirm
```Kotlin
confirm([title = ""], message = "", [positiveButton = ""], [negitiveButton = ""], callback: Unit())
```

Display AlertDialog instantly
* title: String
* message: String
* positiveButton: String - default is android.R.string.ok 
* negitiveButton: String - default is android.R.string.no
* callback: Unit

### selector
```Kotlin
selector([title = ""], items: List<CharSequence>, callback: Unit())
selector([title = ""], items: List<T>, callback: Unit())
```

Display List-picker AlertDialog instantly
* title: String
* items: List, Generic Type is allowed.
* callback: Unit

### progress
```Kotlin
var diaiog:DialogInterface = progress([title = ""], message = ""])
```

Display ProgressDialog (SPINNER STYLE)
* title: String
* message: String