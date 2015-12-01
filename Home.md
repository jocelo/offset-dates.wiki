Welcome to the offset-dates wiki!

In where you can find a lot of examples for the offset-library.

```javascript
od.range('week').offset(1,'week').beginOfDay('start').endOfDay('end').output();
od.offset(1,'week').output();
od.offset(1,'week').output();
```

```javascript
od.holidays();
od.offset(1,'year').holidays();
od.offset(-2,'year').holidays();
```