## class Sensor

`class Sensor` represents a part of an agent that perceives a given stimulus from the `Environment` that the agent is in.

## class Actuator

`class Actuator` represents an agent part that carries out a specific `Action` depending on what the agent decides upon.

## class Mind

`class Mind` represents the logical unit of an agent. It uses `Perception` instances to decide on which `Action` the agent should execute.

## class Body

`class Body` Is a collection of the other classes specified in this file. In doing so, it represents an agent in its entirety and allows `Mind`, `Actuator` and `Sensor` instances to interact with each other.
