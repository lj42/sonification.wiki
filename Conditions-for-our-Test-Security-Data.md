**_THIS IS A DRAFT PLEASE HACK_**

**We're using a sample file of security data from here.**

https://nesg.ugr.es/nesg-ugr16/march_week3.php#INI (the file is `attack_ts_march_week3`)

In short we're going to sonify a time-indexed data table showing a minute-by-minute account of an attack.

The plan is to play different music to denote how the attack is playing out.

**Sound files:**
`STATE (LOOPS) : Stable / Monitoring/ Yellow / Red
DING (ONESHOTS): Ding Stable, Ding Monitoring, Ding Yellow, Ding Red`
Monitoring == green 
_(I can't remember if my naming convention for the sound files is consistent, so Monitoring is also green)_ 

**data**
Header Row is as follows: 
|counter(mins)|Dos|scan44|scan11|nerisbotnet|blacklist|anomaly-udpscan|anomaly-sshscan|anomaly-spam|

The rows have 1 or 0 in each cell.

We're interested in columns which have some '1's in them, otherwise what's the point.

For example if something scores '1' in blacklist this can trigger a state change and therefore a sound event.


**Sonification method** 

Score '0' in all columns: alternate between states `stable A` and `stable B`

_the reason for 2x stable state sound files is that otherwise I believe us puny humans will simply consign the sound to background and then not notice if it changes_

Score '1' in any column changes loop from `stable` to `monitoring` : 

Blacklist: a simple state change from `stable` to `yellow` attack and then back to `green` if `blacklist` returns back to 0 and nothing else is happening:

i.e. 
when Blacklist = 1, state goes from `stable` to `monitoring`.
when Blacklist = 0, state returns to `stable` unless unless there are other anomalies listed below.

`Anomaly-spam`: a one-shot `Ding` notice that there's something up. 
When `Anomaly-spam` = 1 and `Blacklist` = 1, state loop goes from `Green` to `Yellow`. 
If `Blacklist` = 0, these `Dings` become `green`

If `Anomaly-sshscan`= 1 this merits a one-shot `Ding` from `Red` and `state` goes to `Red` as well, 
_I've chosen this to be the critical point where human really needs to know there is an attack going and it's time to fix it, not just be aware of it. In practice they might intervene at `yellow` - but you get the idea, and this is our first alpha_
 
So If `Anomaly-sshscan` = 1, state goes directly `Red`, regardless of other data. 
5mins after `Anomaly-sshscan` = 0, `Ding` goes `Yellow`. 
10 mins after `Anomaly-sshscan` = 0, `Ding` goes `green`.

As part of the exercise let 1min realtime = 0.375se (this is for musical purposes)
 
This means we read a new row every 0.375 seconds which will make a BPM of 90

_This is around about the tempo of slow hiphop / R&B music. In later versions we can be more specific as to genre and preferences of user. but in the first instance we need to just get this thing working the way I'm imagining in my head _

90BPM would mean the loops will fit together perfectly.

**_THIS IS A DRAFT PLEASE HACK_**