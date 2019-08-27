### To enable a toggle
```
mytoggle = true
```

### To disable a toggle
```
mytoggle = false
```

### To enable toggle for 75% of users
```
mytoggle.random.percent = 75
```
Note! Needs an `IUserProvider` to be properly set.
See example [here](https://github.com/Teleopti/Toggle.Net/blob/master/code/Toggle.Net.Tests/TextFile/RandomTest.cs).

### To enable a toggle depending on if `somestring` match a `myregex`
```
mytoggle.myregex.pattern = somestring
```
See example [here](https://github.com/Teleopti/Toggle.Net/blob/master/code/Toggle.Net.Tests/TextFile/RegExTest.cs).

### To enable toggle for certain users
```
mytoggle.user.ids = 23, 44, 113
```
Note! Needs an `IUserProvider` to be properly set.
See example [here](https://github.com/Teleopti/Toggle.Net/blob/master/code/Toggle.Net.Tests/TextFile/UserTest.cs).

### Build your own specification
Implement `IToggleSpecification` and use this from your toggle file.
