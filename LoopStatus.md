`lasso::LoopStatus` holds the state of the game loop that [[lasso::MainLoop|MainLoop]] runs.
It has the following public member variables:

- `long fps`, which holds the FPS count smoothed by `MainLoop::fps_smoothing`;
- `high_resolution_duration time_frame`, which is how long the last frame took to run
  (`time_curr - time_prev`) and is used to advance `time_simulation_available`;
- `high_resolution_duration time_total_elapsed`, which accumulates the total elapsed time
  since the loop started;
- `high_resolution_duration time_total_simulated`, which accumulates in `MainLoop::delta`
  steps the time spent simulating since the loop started (that is, not the *real* time);
- `high_resolution_duration time_simulation_available`, which holds the time that has
  accumulated and is still available to simulate since the last simulation (the `lag` from
  [Game Programming Patterns](http://gameprogrammingpatterns.com/game-loop.html#play-catch-up));
- `high_resolution_clock::time_point time_curr`, the point in time that the current frame started;
- `high_resolution_clock::time_point time_prev`, the point in time that the previous frame started.
