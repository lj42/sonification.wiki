**_THIS IS A DRAFT PLEASE HACK_**

**We're using a sample file of security data from here.**

https://nesg.ugr.es/nesg-ugr16/march_week3.php#INI (the file is `attack_ts_march_week3`)

In short we're going to sonify a time-indexed data table showing a minute-by-minute account of an attack.

The plan is to play different music to denote how the attack is playing out.

**Sound files:**
`STATE (LOOPS) : Stable / Monitoring/ Yellow / Red
DING (ONESHOTS): Ding Stable, Ding Monitoring, Ding Yellow, Ding Red`

**data**
Header Row is as follows: 
|counter(mins)       |Dos|scan44|scan11|nerisbotnet|blacklist|anomaly-udpscan|anomaly-sshscan|anomaly-spam|

The rows have 1 or 0 in each cell.

For example if something scores '1' in blacklist that will come up as 1 then this would trigger a state change.


**Sonification method** 

Score '0' in all columns: alternate between stable state A and stable state B
_the reason for 2x stable state sound files is that otherwise I believe us puny humans will simply consign the sound to background and then not notice if it changes_

Score '1' in any of the following columns: 

Blacklist: a simple state change from stable to attack and then back to stable I think.
when Blacklist = 1, state goes from stable to monitoring. 
If Blacklist then returns to 0 state goes back to stable unless there are other anomalies.

Anomaly-spam: a one-shot 'Ding' notice that there's something up. When Anomaly-spam = 1 and Blacklist = 1, state goes from monitoring to Yellow. If Blacklist = 0, these Dings are Monitoring

Anomaly-sshscan: a one-shot 'Ding' from Red. If Anomaly-sshscan=1, state goes directly Red, regardless of other data. 5mins after Anomaly-sshscan = 0, Ding goes Yellow. 10 mins, Ding = Monitoring.

As part of the exercise 1min realtime = 0.375sec for musical purposes making a BPM of 90, around about the tempo of slow hiphop / R&B music. 90BPM would mean the loops will fit together perfectly.

**_THIS IS A DRAFT PLEASE HACK_**

