## jack setup
In order to use Valhalla Tracker, you will need to have JACK set up and running, which in simplest cases boils down to installing QJackCtl and starting it. Real-time scheduling is not a requirement, but of course won't hurt. As with any music software, the less latency, the better. You will also need some (soft) synths to connect to. Personally, I use qsynth for testing/development. For more advanced set-ups, you can try Carla and of course real hardware.

It is important that whatever synth setup you use, it connects through jack-midi. Bridging will work real-time, but won't allow freewheel rendering, which it one of the main "selling points" of the app.

If you have a midi controller, I strongly suggest you use it. Vht was written with one in mind.

## ports

