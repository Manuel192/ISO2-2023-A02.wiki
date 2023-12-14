# Workflow traceability

<table>
<thead style="text-align:center">
  <tr>
    <th><b>Iteration</b></th>
    <th><b>Requirements</b></th>
    <th><b>Use Cases</b></th>
    <th><b>Name</b></th>
    <th><b>Systems</b></th>
    <th><b>Module</b></th>
    <th><b>Classes</b></th>
  </tr>
</thead>
<tbody style="text-align:center">
  <tr style="text-align:center">
    <td rowspan="2">It 1</td>
    <td rowspan="2"><p>ORG.FR.1</p><p>SERV.FR.1</p></td>
    <td rowspan="2">UC1</td>
    <td rowspan="2">Add – Delete – Edit – Display – Plan an Event.</td>
    <td><p>ORG v.0.1.0</p></td>
    <td><p>M.ORG.1 v.0.1.0</p></td>
    <td><p>Event v.0.1.0</p> <p>UI_DisplayEvents v.0.1.0</p><p>UI_CrudEvent v.0.1.0</p><p>Control_Events v.0.1.0</p><p>Event_Types v.0.1.0 </p>Event_Client_DAO	v.0.1.0 </p><p>Event_Client_Communicator v.0.1.0 </p></td>
  </tr>
  <tr style="text-align:center">
    <td>SER v.0.1.0</td>
    <td>M.SER.1 v.0.1.0</td>
    <td><p>Event v.0.1.0</p><p>Server_Event_Communicator v.0.1.0</p><p>Event_Server_DAO v.0.1.0</p><p>Broker v.0.1.0</p></td>
  </tr>

  <tr style="text-align:center">
    <td rowspan="2">It 2</td>
    <td rowspan="2"><p>ORG.FR.2</p><p>SERV.FR.2</p></td>
    <td rowspan="2">UC2</td>
    <td rowspan="2">Collect attendance to an event.</td>
    <td><p>ORG v.0.2.0</p></td>
    <td><p>M.ORG.1 v.0.2.0</p></td>
    <td><p>Event v.0.1.0</p> <p>UI_CollectAttendance_F2F v.0.1.0</p><p>UI_CollectAttendance_Online v.0.1.0</p><p>Attendance v.0.1.0</p><p>Attendance_Client_DAO v.0.1.0 </p><p>Client_Attendance_Communicator v.0.1.0 </p></td>
  </tr>
  <tr style="text-align:center">
    <td>SER v.0.2.0</td>
    <td>M.SER.1 v.0.2.0</td>
    <td><p>Server_Attendance_Communicator v.0.1.0</p><p>Attendance v.0.1.0</p><p>Attendance_Server_DAO v.0.1.0</p><p>Broker v.0.2.0</p></td>
  </tr>

<tr style="text-align:center">
    <td rowspan="2">It 3</td>
    <td rowspan="2"><p>ORG.FR.2</p><p>SERV.FR.2</p></td>
    <td rowspan="2">UC13</td>
    <td rowspan="2">Assign member to a course..</td>
    <td><p>MAN v.0.1.0</p></td>
    <td><p>M.MAN.1 v.0.1.0</p></td>
    <td><p>Course v.0.1.0</p><p>UI_AssignToCourse v.0.1.0</p> <p>Control_Assignment v.0.1.0</p> <p>Member v.0.1.0</p> <p>Member_Type v.0.1.0</p> <p>Attendance_Client_DAO v.0.1.0 </p><p>Assignment_Communicator v.0.1.0 </p></td>
  </tr>
  <tr style="text-align:center">
    <td>SER v.0.3.0</td>
    <td>M.SER.1 v.0.3.0</td>
    <td><p>Server_Assignment_Communicator v.0.1.0</p><p>Assignment v.0.1.0</p><p>Assignment_Server_DAO v.0.1.0</p></td>
  </tr>

  <tr style="text-align:center">
    <td rowspan="2">It 4</td>
    <td rowspan="2"><p>ORG.FR.8</p><p>SERV.FR.8</p></td>
    <td rowspan="2">UC8</td>
    <td rowspan="2">Register attendance.</td>
    <td><p>ATT v.0.1.0</p></td>
    <td><p>M.ATT.1 v.0.1.0</p></td>
    <td><p>Course v.0.1.0</p><p>UI_AddToCalendar v.0.1.0</p> <p>Control_Calendar v.0.1.0</p> <p>Member v.0.1.0</p> <p>User v.0.1.0</p> <p>Alarm v.0.1.0 </p><p>Client_Communicator v.0.1.0 </p></td>
  </tr>
  <tr style="text-align:center">
    <td>SER v.0.4.0</td>
    <td>M.SER.1 v.0.4.0</td>
    <td><p>Server_Communicator v.0.1.0</p><p>User v.0.1.0</p><p>Calendar_DAO v.0.1.0</p><p>Alarm v.0.1.0</p></td>
  </tr>
</tbody>
</table>
