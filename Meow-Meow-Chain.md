¿Alguna vez soñaste con crear un gran piano pero las 10 entradas del Meow Meow no son suficientes para ti? ¿o simplemente te gustaría unir el poder de los meow meows? Te presentamos _**"La cadena de Meow Meow"**_

## MakeCode

Lo primero que deberas hacer es entrar a MakeCode

### Meow Meow Host 

`jacdac.keyboardService.start()`


### Meow Meow Peripheral
```
enum JacDacMessage {
    message1 = 49434,
    start = 56380
}
input.touchA0.onEvent(ButtonEvent.Down, function () {
    jacdac.keyboardClient.mediaKey(JDKeyboardMediaKey.Mute, JDKeyboardKeyEvent.Press)
})
input.touchA5.onEvent(ButtonEvent.Down, function () {
    jacdac.keyboardClient.key("a", JDKeyboardKeyEvent.Press)
})
input.touchA1.onEvent(ButtonEvent.Down, function () {
    jacdac.keyboardClient.mediaKey(JDKeyboardMediaKey.VolumeUp, JDKeyboardKeyEvent.Press)
})
input.touchA2.onEvent(ButtonEvent.Down, function () {
    jacdac.keyboardClient.mediaKey(JDKeyboardMediaKey.VolumeDown, JDKeyboardKeyEvent.Press)
})
input.touchA3.onEvent(ButtonEvent.Down, function () {
    jacdac.keyboardClient.key("b", JDKeyboardKeyEvent.Press)
})
input.touchA4.onEvent(ButtonEvent.Down, function () {
    jacdac.keyboardClient.key("b", JDKeyboardKeyEvent.Press)
})
```