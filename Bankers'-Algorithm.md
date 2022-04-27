# Banker's Algorithm 01

Assume that there are 5 process P0 through P4 and 4 types of resources. At T0 we have the following system state:

<table>
    <tr>
        <th rowspan="2">Process</th>
        <th colspan="4">Allocation of Resources</th>
        <th colspan="4">Maximum Demand</th>
        <th colspan="4">Available Resources</th>
    </tr>
    <tr>
        <td>A</td><td>B</td><td>C</td><td>D</td>
        <td>A</td><td>B</td><td>C</td><td>D</td>
        <td>A</td><td>B</td><td>C</td><td>D</td>
    </tr>
    <tr>
        <td>P0</td>
        <td>0</td><td>1</td><td>1</td><td>0</td>
        <td>0</td><td>2</td><td>1</td><td>0</td>
        <td>1</td><td>5</td><td>2</td><td>0</tf>    
    </tr>
    <tr>
        <td>P1</td>
        <td>0</td><td>2</td><td>3</td><td>1</td>
        <td>1</td><td>6</td><td>5</td><td>2</td>
    </tr>
    <tr>
        <td>P2</td>
        <td>1</td><td>3</td><td>6</td><td>5</td>
        <td>2</td><td>3</td><td>6</td><td>6</td>
    </tr>
    <tr>
        <td>P3</td>
        <td>0</td><td>6</td><td>3</td><td>2</td>
        <td>0</td><td>6</td><td>5</td><td>2</td>
    </tr>
    <tr>
        <td>P4</td>
        <td>0</td><td>0</td><td>1</td><td>4</td>
        <td>0</td><td>6</td><td>5</td><td>6</td>
    </tr>
</table>

a. What is Need Matrix and Total Resource Vector(TRV)?

b. Is the system in a safe state?

c. If a request from process P0 arrives for (0, 4, 2, 0) can the request be granted immediately.

# Banker's Algorithm 02

A system has four processes and five allocatable resources. The current allocation and maximum needs are as follows:

<table>
    <tr>
        <th rowspan="2">Process</th>
        <th colspan="5">Allocated</th>
        <th colspan="5">Maximum</th>
        <th colspan="5">Available</th>
    </tr>
    <tr>
        <td>A</td><td>B</td><td>C</td><td>D</td><td>E</td>
        <td>A</td><td>B</td><td>C</td><td>D</td><td>E</td>
        <td>A</td><td>B</td><td>C</td><td>D</td><td>E</td>
    </tr>
    <tr>
        <td>A</td>
        <td>1</td><td>0</td><td>2</td><td>1</td><td>1</td>
        <td>1</td><td>1</td><td>2</td><td>1</td><td>3</td>
        <td>0</td><td>0</td><td></td><td>1</tf><td>1</td>    
    </tr>
    <tr>
        <td>B</td>
        <td>2</td><td>0</td><td>1</td><td>1</td><td>0</td>
        <td>2</td><td>2</td><td>2</td><td>1</td><td>0</td>
    </tr>
    <tr>
        <td>C</td>
        <td>1</td><td>1</td><td>0</td><td>1</td><td>0</td>
        <td>2</td><td>1</td><td>3</td><td>1</td><td>0</td>
    </tr>
    <tr>
        <td>D</td>
        <td>1</td><td>1</td><td>1</td><td>1</td><td>0</td>
        <td>1</td><td>1</td><td>2</td><td>2</td><td>1</td>
    </tr>
</table>
What is the smallest value of x for which this is a safe mode.

# Banker's Algorithm 03

Consider the following snapshot of a system:

<table>
    <tr>
        <th rowspan="2">Process</th>
        <th colspan="4">Allocation</th>
        <th colspan="4">Max</th>
        <th colspan="4">Available</th>
    </tr>
    <tr>
        <td>A</td><td>B</td><td>C</td><td>D</td>
        <td>A</td><td>B</td><td>C</td><td>D</td>
        <td>A</td><td>B</td><td>C</td><td>D</td>
    </tr>
    <tr>
        <td>P0</td>
        <td>0</td><td>0</td><td>1</td><td>2</td>
        <td>0</td><td>0</td><td>1</td><td>2</td>
        <td>1</td><td>5</td><td>2</td><td>0</tf>    
    </tr>
    <tr>
        <td>P1</td>
        <td>1</td><td>0</td><td>0</td><td>0</td>
        <td>1</td><td>7</td><td>5</td><td>0</td>
    </tr>
    <tr>
        <td>P2</td>
        <td>1</td><td>3</td><td>5</td><td>4</td>
        <td>2</td><td>3</td><td>5</td><td>6</td>
    </tr>
    <tr>
        <td>P3</td>
        <td>0</td><td>6</td><td>3</td><td>2</td>
        <td>0</td><td>6</td><td>5</td><td>2</td>
    </tr>
    <tr>
        <td>P4</td>
        <td>0</td><td>0</td><td>1</td><td>4</td>
        <td>0</td><td>6</td><td>5</td><td>6</td>
    </tr>
</table>

a. What is Need Matrix and Total Resource Vector(TRV)?

b. Is the system in a safe state?

c. If a request from process P1 arrives for (0, 4, 2, 0) can the request be granted immediately.