## Functional Requirements

### Use Case Diagram
![Use-case Diagram](https://raw.githubusercontent.com/wiki/HitchhikifyTeam/hitchhikify/images/usecases.png)
[Click here to edit the diagram](https://www.draw.io/?title=usecases.png&url=https%3A%2F%2Fraw.githubusercontent.com%2Fwiki%2FHitchhikifyTeam%2Fhitchhikify%2Fimages%2Fusecases.png%3Ft%3D0), you can read [here](https://github.com/HitchhikifyTeam/hitchhikify/wiki/How-to-work-with-this-wiki#how-to-edit-images) how to edit images

One more use case: When the user is not moving send notification and ask if the ride is over
Another one: view statistics

### Use case descriptions

<table>
<tr>
<td></td><td><b>SSA1</b></td>
</tr>
<tr>
<td><b>Name</b></td>
<td>
Start a ride
</td>
</tr>
<tr>
<td><b>Goal</b></td>
<td>
As a hitchhiker I want to be able to tell the system that the next ride have been started so that the system calculates my statistics correctly. 
</td>
</tr>
<tr>
<td><b>Roles</b></td>
<td>
Hitchhiker
</td>
</tr>
<tr>
<td><b>Preconditions and Input</b></td>
<td>
<ul>
<li>Hitchhiker has one active trip</li>
<li>App is in the state 'Waiting for a ride'</li>
</ul>
</td>
</tr>
<tr>
<td><b>Description</b></td>
<td>
<ol>
<li>Hitchhiker executes 'Start ride' function</li>
<li>System changes the state to 'During the ride' and starts showing the number of kilometers since the start of the ride and statistics of the whole trip:
<ul>
<li>number of rides = number of cars</li>
<li>duration of the trip</li>
<li>kilometers since the beginning of the trip</li>
<li>average speed for the whole trip</li>
</ul>
see <a href="https://github.com/HitchhikifyTeam/hitchhikify/wiki/Mockups#mockup-1">the mockup</a>
</li>
</ol>
</td>
</tr>
<tr>
<td><b>Exceptions</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Alternative descriptions</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Business rules</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Quality Requirements</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Business data</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Postconditions and output</b></td>
<td>
The system is in the 'Ride' state
</td>
</tr>
</table>

<table>
<tr>
<td></td><td><b>SSA2</b></td>
</tr>
<tr>
<td><b>Name</b></td>
<td>
Finish a ride
</td>
</tr>
<tr>
<td><b>Goal</b></td>
<td>
As a hitchiker i want to be able to tell the system that the ride is over so that the system calculates my statistics correctly.
</td>
</tr>
<tr>
<td><b>Roles</b></td>
<td>
Hitchhiker
</td>
</tr>
<tr>
<td><b>Preconditions and Input</b></td>
<td>
The system is in the state 'Ride'
</td>
</tr>
<tr>
<td><b>Description</b></td>
<td>
<ol>
<li>Hitchhiker executes 'Finish ride' function</li>
<li>System changes the state to 'Waiting for the ride' and starts showing how much time the hitchhiker is waiting for the next ride and statistics of the whole trip:
<ul>
<li>number of rides = number of cars</li>
<li>duration of the trip</li>
<li>kilometers since the beginning of the trip</li>
<li>average speed for the whole trip</li>
</ul>
see <a href="https://github.com/HitchhikifyTeam/hitchhikify/wiki/Mockups#mockup-2">the mockup</a>
</li>
</ol>
</td>
</tr>
<tr>
<td><b>Exceptions</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Alternative descriptions</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Business rules</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Quality Requirements</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Business data</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Postconditions and output</b></td>
<td>

</td>
</tr>
</table>


<table>
<tr>
<td></td><td><b>SSA3</b></td>
</tr>
<tr>
<td><b>Name</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Goal</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Roles</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Preconditions and Input</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Description</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Exceptions</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Alternative descriptions</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Business rules</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Quality Requirements</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Business data</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Postconditions and output</b></td>
<td>

</td>
</tr>
</table>


<table>
<tr>
<td></td><td><b>SSA1</b></td>
</tr>
<tr>
<td><b>Name</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Goal</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Roles</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Preconditions and Input</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Description</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Exceptions</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Alternative descriptions</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Business rules</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Quality Requirements</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Business data</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Postconditions and output</b></td>
<td>

</td>
</tr>
</table>


<table>
<tr>
<td></td><td><b>SSA1</b></td>
</tr>
<tr>
<td><b>Name</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Goal</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Roles</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Preconditions and Input</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Description</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Exceptions</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Alternative descriptions</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Business rules</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Quality Requirements</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Business data</b></td>
<td>

</td>
</tr>
<tr>
<td><b>Postconditions and output</b></td>
<td>

</td>
</tr>
</table>


## Quality Requirements

## Constraints