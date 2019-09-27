### Input
CSV files for daily attendance recorded through biometric devices. Files must not have any empty columns. The first line of these files usually have the date - this line must be removed. The first line should be the header line. Below is a sample of the input files - notice that the first row is the header and the next are the data rows

`SNo,E. Code,Name,Shift,InTime,OutTime,WorkDur,OT,TotDur,Status`<br>
`1,2594,VILASH MANJHI (M-249),NS,,,0:00,0:00,0:00,Absent`<br>
`1,5027,SUKUMAR BISWAS,NS,,,0:00,0:00,0:00,Absent`<br>
`1,2527,RAHUL KUMAR (M-106),NS,,,0:00,0:00,0:00,Absent`<br>
`2,2528,MANTU KUMAR (M-107),NS,,,0:00,0:00,0:00,Absent`<br>

### Code
`reporting.py` generates CSV data from a range of data inputs. `viz.py` generates plotly figures - it uses `hr.py` (which generates data for employee attendances) and `production.py` (which generates cost of production data)


