# Pixel-Fold-Display-Switcher
A known bug in the Sensor HAL causes the hinge angle sensor to deliver **zero events** to the Android framework after booting into the OS. The `FoldableDeviceStateProvider` continuously throws `IllegalStateException: Have not received sensor event`, and the outer display never activates.
