<!--
module_id: isr
author:   David Croft
email:    david.croft@warwick.ac.uk
version: 0.1.0

language: en
narrator: UK English Female

mode: Textbook

title: Interrupts, Timers and State Machines
comment: Introduces interrupts, non-blocking timing and finite state machines in Arduino.
long_description: Explains interrupt service routines, timer-driven tasks, timer overflow and enum-based finite state machines.
estimated_time_in_minutes: -1

@learning_objectives
- Explain how interrupts and interrupt service routines respond to events.
- Share information safely between an ISR and the main loop.
- Schedule tasks without blocking and handle timer rollover.
- Represent system states and transitions using an enum and a switch statement.
@end

import: https://raw.githubusercontent.com/liaTemplates/AVR8js/main/README.md
import: https://raw.githubusercontent.com/dscroft/mermaid_template/refs/heads/master/README.md
import: ../assets/macros.md

@style
.flex-container {
    display: flex;
    flex-wrap: wrap; /* Allows the items to wrap as needed */
    align-items: stretch;
    gap: 20px; /* Adds both horizontal and vertical spacing between items */
}

.flex-child { 
    flex: 1;
    margin-right: 20px; /* Adds space between the columns */
}

@media (max-width: 600px) {
    .flex-child {
        flex: 100%; /* Makes the child divs take up the full width on slim devices */
        margin-right: 0; /* Removes the right margin */
    }
}
@end
-->

# Interrupts, Timers and State Machines

An embedded system often needs to do several things at once: watch a button,
flash an LED and respond to a sensor. A microcontroller can switch between
small pieces of work quickly, but a long wait or a long interrupt handler can
make it miss other events.

@overview

# Blocking and Non-Blocking Code

Consider a loop that flashes an LED and checks a button:

```cpp
void loop()
{
  // flash led
  digitalWrite(ledPin, HIGH);
  delay(3000);
  digitalWrite(ledPin, LOW);
  delay(3000);

  // Check the button here.
  if( digitalRead(buttonPin) == HIGH )
  {
    do_something();
  }
}
```

During each `delay()` for the LED, we cannot check the state of the button.
A short press can be missed entirely. 
This is called 'blocking' code, because it blocks the execution of other parts of our code.

---------------------------------------

`delay()` statements are one of the main causes of blocking code. 
Assuming that we want to be able to check the button state *and* flash the LED, one solution is to use a timer.

```cpp Non-blocking LED
const unsigned long interval = 1000; // milliseconds
unsigned long lastToggle = 0;

void setup()
{
  pinMode(ledPin, OUTPUT);
}

void loop()
{
  unsigned long now = millis();

  // it has been interval time since we last changed
  if( now - lastToggle >= interval )
  {
    lastToggle = now; // update the timer
    digitalWrite(ledPin, !digitalRead(ledPin)); // toggle the led
  }

  // Check the button here.
  if( digitalRead(buttonPin) == HIGH )
  {
    do_something();
  }
}
```

`millis()` gives the number of milliseconds since startup as an `unsigned long`. 
When the interval has elapsed, the LED changes and the time of that change is recorded. Between changes, `loop()` remains free to do
other work. 

Non-blocking does not mean instantaneous: the button is only checked when the loop reaches its input code. 
Each task must finish quickly enough for the responsiveness required. 
A short `delay()` can be appropriate for a simple test or during initialisation, but avoid long delays when other work needs attention.


## Scheduling More Than One Task

Each task can have its own interval and previous execution time:

```cpp Two periodic tasks
const unsigned long ledInterval {500UL};
const unsigned long reportInterval {2000UL};
unsigned long lastLed {0};
unsigned long lastReport {0};

void setup()
{
  pinMode(LED_BUILTIN, OUTPUT);
}

void loop()
{
  const unsigned long now = millis();

  if( now - lastLed >= ledInterval )
  {
    lastLed = now; // skip to now
    digitalWrite(LED_BUILTIN, !digitalRead(LED_BUILTIN));
  }
  
  if( now - lastReport >= reportInterval )
  {
    lastReport += reportInterval; // advance by interval
    Serial.println("Still running");
  }
}
```

The LED toggles approximately every half second and a message is printed
approximately every two seconds. 

If the loop is busy when a task becomes due, the task runs late; this is cooperative scheduling, not a guarantee of precise timing. 

Setting the previous time to `now` skips missed occurrences and can introduce drift. 
Advancing it by the interval instead maintains the intended schedule, but needs an explicit policy for catching up or skipping work if the program cannot keep up with the desired frequency.

<div class="pass-task">
@boxheader(Question)

**What happens to the LED task if another task blocks the loop for five seconds?**

[( )] The LED continues to toggle on schedule.
[(X)] The LED task cannot run until the blocking task finishes.
[( )] The timer resets the Arduino.
***
`millis()` continues to advance, but the loop cannot check it or update the
LED until the blocking task returns. This example skips missed toggles.
***
</div>




# Timer Rollover and Overflow

Counters have a fixed number of bits. An unsigned counter wraps from its
maximum value back to zero. This wrapping is also called rollover or overflow.
For example, an 8-bit counter goes from 0 to 255 and then wraps to 0.

## `millis()` Rollover

On these Arduino boards `millis()` is an unsigned 32-bit millisecond count.
It wraps after $2^{32}$ milliseconds, approximately 49.7 days. 

Rollover does not mean the board resets, but comparing time values from different sides of the rollover can cause issues.

Use **unsigned subtraction** to compare elapsed time:

```cpp
const unsigned long interval {100};
unsigned long now = millis();
if( now - lastAction >= interval )
{
  lastAction = now;
  // Run the task.
}
```

-----------------------------

<script> 
let output = "LIASCRIPT: **Timer rollover example**\n\n<!-- data-sortable=\"false\" data-type=\"none\" -->\n";
output += "| `now` | `lastAction` | `now - lastAction` | `now - lastAction >= interval` |\n";
output += "|---|---|---|---|\n";

let limit = 4294967296;
let now = limit - 3;
let last = limit - 97;
let interval = 100;
for( let i=0; i<10; i+=1, now+=1 )
{
  let n = now % limit;
  let nl = (n - last + limit) % limit;
  let li = nl >= interval;
  
  output += '| ' + n + ' | ' + last + ' | ' + nl + ' | ' + li + ' |\n'
}

output
</script>

Unsigned subtraction handles rollover as long as less than one full counter cycle ($2^{32}$ milliseconds) has elapsed since `lastAction`. 
Use `unsigned long` for `now`, `lastAction`, and `interval`.

Generally avoid comparing `now >= lastAction + interval` as the addition can wrap and make the comparison
report that the deadline has arrived too early.

<div class="learn-more">
@boxheader(Learn more)

Famously this sort of [issue hit the Boeing 787 Dreamliner](https://www.i-programmer.info/news/149-security/8548-reboot-your-dreamliner-every-248-days-to-avoid-integer-overflow.html).

Although in that case it is a *signed* 32bit integer counting seconds.
</div>


<div class="pass-task">
@boxheader(Question)

An 8-bit unsigned counter moves from 250 to 5. How many ticks have elapsed?

[( )] 245
[(X)] 11
[( )] 10
***
There are six ticks from 250 through the wrap to 0, then five more to 5.
Unsigned 8-bit elapsed arithmetic gives 11.
***
</div>


# Interrupt Service Routines

An **interrupt** is a signal that asks the processor to respond to an event.
Interrupts can be triggered by multiple sources:

- A change on an input pin.
- Data arriving at a communication peripheral. 
- Interrupt timer.

An **interrupt service routine** (ISR) is the function run in response. 
On a simple Arduino, normal execution is interrupted, the ISR runs, and execution then resumes where it was interrupted.

So an interrupt can occur while the program is doing something else, it responds to the interrupt and then goes back to what it was doing.

```mermaid @mermaid
sequenceDiagram
    participant Event as Interrupt event
    participant Main as Main program (loop)
    participant ISR as Interrupt service routine
    Note over Main: Normal execution
    Event-->>Main: Interrupt occurs
    Main->>ISR: Pause main execution and run ISR
    activate ISR
    ISR-->>Main: Return from ISR
    deactivate ISR
    Note over Main: Resume where execution was interrupted
```

An interrupt is useful when an event must be noticed promptly or might be missed between input checks. 
It is not automatically better than polling: polling is often simpler for slow inputs such as push buttons.


## External Interrupts

Arduino's `attachInterrupt()` connects a supported input interrupt to a function:

```cpp
void handler()
{
  // handle the interrupt
}

attachInterrupt(digitalPinToInterrupt(pin), handler, mode);
```

`digitalPinToInterrupt()` translates a pin to the interrupt identifier expected by the board core. 
Not all pins support interrupts, read the documentation for your MCU. 
On an Uno (including the R4 wifi), pins 2 and 3 support these external interrupts. 

Relevant modes include `RISING`, `FALLING` and `CHANGE` although this can differ by board.

- `RISING`: triggers when the pin goes LOW -> HIGH.
- `FALLING`: triggers when the pin goes HIGH -> LOW.
- `CHANGE`: triggers when the pin goes LOW -> HIGH or HIGH -> LOW.

If you no longer need the interrupt you can remove it using `detachInterrupt()`.

---------------------------------------

<!--- Staff note: yes the Serial.println(counter) statement is unsafe in this example
  because it's non-atomic, will cover that in a bit --->

<div id="isr-example">
  <wokwi-pushbutton pin="2"></wokwi-pushbutton>
</div>

```cpp ISR example
#include <Arduino.h>

const uint8_t buttonPin {2};
volatile unsigned int counter {0};

void isr()
{
  ++counter;
}

void setup()
{
  Serial.begin(9600);
  pinMode(buttonPin, INPUT_PULLUP);
  attachInterrupt(digitalPinToInterrupt(buttonPin), isr, CHANGE);
}

void loop()
{
  Serial.println(counter);

  delay( 5000 );
}
```
@AVR8js.sketch(isr-example)

<div class="pass-task">
@boxheader(In the browser)

Run the example.

- Press the button multiple times quickly.

See how although the main program `loop()` is being blocked with a long `delay()` statement, the counter is still being incremented correctly.
</div>

<div class="pass-task">
@boxheader(Question)

Why does one complete button press and release usually increase the counter by 2?

[( )] `delay(5000)` calls the ISR once when it starts and once when it ends.
[(X)] `CHANGE` triggers on both the press edge and the release edge.
[( )] The `++counter` statement adds 2 each time it runs.
[( )] `loop()` increments the counter once while printing it.
***
With `CHANGE`, the ISR runs whenever the input changes level. 
A press causes one edge and releasing the button causes the other. 
To avoid this use `RISING` or `FALLING` depending on whether you want the switch to respond when the button is pressed, or when it is released and whether the pin is wired as pull up or pull down.
***
</div>


## Writing Safe ISRs

An ISR pauses normal program execution until it returns, so use it only for time-critical work.

- **Keep the handler short.** Record the event or capture the minimum data
  needed, then do longer work in `loop()`. The acceptable execution time
  depends on the system's timing requirements.
- **Avoid waiting and printing.** Do not use `delay()` in an ISR; it depends
  on timekeeping interrupts and may not work there. Serial output can block
  or disrupt timing. On an AVR Arduino, `millis()` does not advance while an ordinary
  ISR is running.
- **Name handlers for their purpose**, such as `button_pressed()`.
- **Understand missed events.** A boolean flag means “one or more events
  occurred”, not how many. A counter or buffer may be needed when each event
  matters; these have finite capacity too.


### Shared data and atomic access

An ISR and the main program can both access shared variables. 

Mark a shared variable that an ISR changes as `volatile`.
This is especially important if you are setting optimisation flags (i.e. `-O3`). 
A common optimisation is when the compiler sees that the same variable is being accessed multiple times without being changed, this can normally be optimised so that the variable is only accessed once and reused.
But this is *not* true if the variable is being changed by an ISR. Just because the variable is not being changed in the main loop, does not mean that the ISR has not triggered and changed it outside of the loop.
Marking the variable `volatile` indicates that it can change unexpectedly and not all optimisations are appropriate.

However, `volatile` does not make accessing a shared variable safe. 
On an 8-bit AVR, even reading a 32 bit `unsigned long` takes multiple steps and an ISR could run between them. 
A multi-step operation such as copying and then clearing a counter can also lose an increment if the ISR runs between those steps.

<div class="important">
@boxheader(Important)

On the 32bit Renesas processor in the Uno R4, reading 32bit variables should be an atomic (happens in a single step) operation.

However larger variables (i.e. `String`) or arrays would/could still have this issue.
</div>

<!--- staff note: 
Doing this with noInterrupts() instead of ATOMIC_BLOCK because we want Uno R4 compatibility --->

To protect sections where an ISR must not run, temporarily disable interrupts.
As with the ISRs themselves, these "atomic" sections sections should be kept as short as possible since triggers may be lost whilst interrupts are disabled.

---------------------------------

<div id="button-interrupt-demo">
  <wokwi-pushbutton pin="2"></wokwi-pushbutton>
</div>

```cpp Atomic section example
#include <Arduino.h>

const uint8_t buttonPin {2};
volatile unsigned int counter {0};

void isr()
{
  ++counter;
}

void setup()
{
  Serial.begin(9600);
  pinMode(buttonPin, INPUT_PULLUP);
  attachInterrupt(digitalPinToInterrupt(buttonPin), isr, CHANGE);
}

void loop()
{
  // Keep the read and reset together so an ISR cannot increment between them.
  noInterrupts();
  unsigned int c = counter;
  counter = 0;
  interrupts();

  Serial.println(c);

  delay(5000);
}
```
@AVR8js.sketch(button-interrupt-demo)

<div class="pass-task">
@boxheader(Question)

Why is `volatile` alone not enough for a counter shared with an ISR?

[( )] It makes the counter read-only.
[(X)] Reading or changing the counter can require multiple operations that an interrupt can split.
[( )] It prevents the compiler from generating an ISR.
***
`volatile` ensures accesses are made, but does not make a multi-byte access or
a read-modify-write sequence indivisible.
***
</div>

# Finite State Machines

A **finite state machine** (FSM) describes a system as a finite set of states, with rules for moving between them. 
The current state determines which behaviour is appropriate. 
A **transition** changes the current state when an event or condition occurs.

Finite state machines are commonly used for simple game AI, robot control, domestic appliances, traffic lights and other systems with a limited set of behaviours.

----------------------------------------

For example, a timed indicator could have three states:

<section class="flex-container">
<div class="flex-child">
| State | Behaviour | Transition |
|---|---|---|
| `Waiting` | LED off | After 1 second, enter `Active` |
| `Active` | LED on | After 3 seconds, enter `Pause` |
| `Pause` | LED off | After 2 seconds, return to `Waiting` |
</div>
<div class="flex-child">
```mermaid @mermaid 
stateDiagram-v2
    [*] --> Waiting
    Active --> Pause: After 3 seconds
    Pause --> Waiting: After 2 seconds
    Waiting --> Active: After 1 second
```

Here you see a state diagram. 
These are used to describe both the different states in a FSM and also what causes the state transitions.
</div>
</section>


## State Machine timer example

<div id="fsm-demo">
  <wokwi-led pin="13"></wokwi-led>
</div>

```cpp -states.h
#include <Arduino.h>

enum class State
{
  Waiting,
  Active,
  Pause
};

State state {State::Waiting};
unsigned long stateStarted {0};

void enter_state(State next)
{
  // print name
  String stateNames[] {"Waiting", "Active", "Pause"};
  Serial.println( stateNames[static_cast<int>(next)] );

  // change state and record time
  state = next;
  stateStarted = millis();
}

unsigned long state_age()
{
  return millis() - stateStarted;
}
```
```cpp Enum-based timed state machine
#include "states.h"
#include <Arduino.h>

void setup()
{
  Serial.begin(9600);
  pinMode(LED_BUILTIN, OUTPUT);

  stateStarted = millis();
}

void loop()
{
  switch (state)
  {
    case State::Waiting:
      digitalWrite(LED_BUILTIN, LOW);
      if( state_age() >= 1000UL ) // 1 second
      {
        enter_state(State::Active);
      }
      break;

    case State::Active:
      digitalWrite(LED_BUILTIN, HIGH);
      if( state_age() >= 3000UL ) // 3 seconds
      {
        enter_state(State::Pause);
      }
      break;

    case State::Pause:
      digitalWrite(LED_BUILTIN, LOW);
      if( state_age() >= 2000UL ) // 2 seconds
      {
        enter_state(State::Waiting);
      }
      break;
  }

  // Other short, independent tasks can also run here.
}
```
@AVR8js.project(fsm-demo,states.h,sketch.ino)

When a state is changed, the behaviour of the new state takes effect on the next pass through `loop()`.

Because there are no delays anywhere, other short tasks can run while a state is waiting. 
But we can still complete tasks that have multiple sequential steps, each step is a state and we move through them as each one is achieved.

In the `state_age()` function, the unsigned subtraction also handles `millis()` rollover under the
conditions described earlier.

Watch the built-in LED: it is off in `Waiting`, on in `Active`, then off in
`Pause`. 

<div class="important">
@boxheader(Important)

We are using an `enum class`, which we have not seen before, to define the different states in this example.

An `enum` is a variable type that represents a fixed set of named values. 
It is ultimately an integer type which means that it works really well as a `switch` statement condition, each `case` can be a different one of the named values.

`enum class` has additional constraints that help ensure that variables of this type are not accidentally set to anything other than one one of the named values.
Here, `State` can only be `Waiting`, `Active`, or `Pause`; the state variable cannot be set to other values by mistake.

```cpp
enum class State
{
  Waiting,
  Active,
  Pause
};

State myState {State::Waiting};
```
</div>

<div class="learn-more">
@boxheader(Learn more)

The Embedded Template Library (ETL) has its own [FSM implementation](https://www.etlcpp.com/docs/state-machines/finite-state-machine/) which has a lot of additional functionality over the example shown here.

However it also requires understanding a lot of additional C++ concepts that have not been covered yet.
It can be useful for a real embedded system, but it is more than is needed to understand the FSM concept or complete this module.
</div>

<div class="pass-task">
@boxheader(On the hardware)

Load the example FSM code onto the Uno R4 from your module kit.

- Confirm that the built-in LED is changing as expected.
- Adjust the state timings to keep the LED on longer and confirm it works.
</div>


<div class="good-task">
@boxheader(On the hardware)

Adjust the task so that it controls something different, e.g. the LED matrix.

<div input="submit" default="Hint">
"LIASCRIPT: Assuming you are going the LED matrix route, read the [documentation](https://docs.arduino.cc/tutorials/uno-r4-wifi/led-matrix/)."
</div>
</div>


### Multiple FSMs

A key benefit of our previous example is that none of the states are blocking.
We iterate rapidly through `loop()` and different actions are handled by changing state.

This means that we can have multiple FSMs running simultaneously.
Each with its own transitions and responses.

<div class="adv-task">
@boxheader(On the hardware)

Expand your previous solution so that there are two separate FSMs each running independently.

<script id="button" input="submit" default="Answer">
document.getElementById("answer").style.display = "block";
"Answer"
</script>

<div id="answer" style="display: none">

```cpp statemachine.h
#include <Arduino.h>

/* Templates and classes have not yet been introduced, 
   so this is only an illustrative example.
   Not expecting you to have done it the same way.

   This creates a class that can take different state 
   options and keep track of its own time */
template<typename S>
class Statemachine
{
public:
  /* Get the current FSM state */
  S state() const
  {
    return this->_state;
  }

  /* change the state and update time */
  void enter(S newState)
  {
    this->_state = newState;
    this->_started = millis();
  }

  unsigned long age() const
  {
    return millis() - this->_started;
  }

  /* constructor, requires an initial state */
  Statemachine(S initial)
  {
    this->enter(initial);
  }

private:
  S _state; // store the state
  unsigned long _started; // store the state entry time
};
```
```cpp states.h
#include "statemachine.h"

enum class State
{
  Waiting,
  Active,
  Pause
};

enum class MatrixState
{
  Big,
  Small
};

/* here we are using the class from statemachine.h to declare
  multiple different statemachines without having to duplicate the
  enter(), age() etc functions */
Statemachine<State> ledStateMachine { State::Waiting };
Statemachine<MatrixState> matrixStateMachine { MatrixState::Big };
```
```cpp main.cpp
#include "states.h"
#include <Arduino.h>
#include <Arduino_LED_Matrix.h>

ArduinoLEDMatrix matrix;

void setup()
{
  Serial.begin(9600);
  pinMode(LED_BUILTIN, OUTPUT);
  matrix.begin(); 
}

void loop()
{
  // control the led
  switch(ledStateMachine.state() )
  {
    case State::Waiting:
      digitalWrite(LED_BUILTIN, LOW);
      if( ledStateMachine.age() >= 1000UL ) // 1 second
      {
        ledStateMachine.enter(State::Active);
      }
      break;

    case State::Active:
      digitalWrite(LED_BUILTIN, HIGH);
      if( ledStateMachine.age() >= 3000UL ) // 3 seconds
      {
        ledStateMachine.enter(State::Pause);
      }
      break;

    case State::Pause:
      digitalWrite(LED_BUILTIN, LOW);
      if( ledStateMachine.age() >= 2000UL ) // 2 seconds
      {
        ledStateMachine.enter(State::Waiting);
      }
      break;
  }

  // control the matrix
  switch(matrixStateMachine.state() )
  {
    case MatrixState::Big:
      matrix.loadFrame(LEDMATRIX_HEART_BIG);
      if( matrixStateMachine.age() >= 500UL ) // 0.5 second
      {
        matrixStateMachine.enter(MatrixState::Small);
      }
      break;

    case MatrixState::Small:
      matrix.loadFrame(LEDMATRIX_HEART_SMALL);
      if( matrixStateMachine.age() >= 300UL ) // 0.3 seconds
      {
        matrixStateMachine.enter(MatrixState::Big);
      }
      break;
  }

  // Other short, independent tasks can also run here.
}
```
</div>
</div>

## Events and States

Not every transition needs a timer. An event recorded by an ISR or detected
by polling can be interpreted differently depending on the state:

| Current state | Event | Next state |
|---|---|---|
| `Idle` | Start button | `Running` |
| `Running` | Stop button | `Idle` |
| `Running` | Fault detected | `Fault` |
| `Fault` | Fault cleared and reset requested | `Idle` |

```mermaid @mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Running: Start button
    Running --> Idle: Stop button
    Running --> Fault: Fault detected
    Fault --> Idle: Fault cleared and reset requested
```


Here, the same physical input could have a different meaning in each state.
The ISR should normally record the event; the main loop should decide whether
it is valid in the current state and perform the transition. A safety-critical
fault may require additional hardware or a different design; a simple
software state machine alone is not a safety system.

<div class="good-task">
@boxheader(On your machine)

Extend the timed state machine with a `Finished` state. After `Pause`, enter
`Finished` and keep the LED off instead of restarting. Add a button to return
to `Waiting`. First write a transition table, then implement the states with
an enum and `switch`. Consider switch bounce and test a press in each state.

</div>

<div class="pass-task">
@boxheader(Question)

What should happen to `stateStarted` when the example enters a new state?

[[ ]] It should remain at the time the sketch started.
[[X]] It should be updated to the time of the transition.
[[ ]] It should be set to the duration of the previous state.
***
Each state's duration is measured from its own entry time, so the timestamp
must be updated on each transition.
***
</div>

# Recap 

@recap

-------------------------------

- Keep the loop responsive by splitting work into short, non-blocking tasks.
- An ISR records urgent events; protect shared data and handle missed events.
- Unsigned elapsed-time subtraction handles `millis()` rollover.
- Use enum states with an FSM to make behaviour and transitions explicit.
