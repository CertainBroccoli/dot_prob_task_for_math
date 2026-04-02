The Dot-Probe task
-------------------
This is a dot-probe task for math. This project is eddited from the project The Dot-Probe task.The material used comes from Attentional bias in math anxiety（Rubinsten et.,2015).

The Dot-Probe task is a measure of attentional bias towards stimuli. It was first described by MacLeod et al. (1986).  This demo is based on a paper by Putwain et al. (2011), which aimed to measure attentional bias towards exam related stimuli (Note that because this study was based in the UK this includes UK specific terms e.g. "GCSE").

In the task, a fixation cross is presented for a short period (500ms) followed by a word pair for 500ms. In the word pair one word presents a "threat-related" word (in this case exam related terms) and the other presents a "neutral" word. Following this, one of the words is replaced by a probe, an arrow facing left or right. The participant is instructed to press the Z key if the probe points left and the M key if the probe points right. 

The primary outcome measure is response times for when the probe replaces the threatening versus neutral words. 

We have made some minor adjustments to this demo compared with the original paper - for example presenting trial-by-trial feedback. This is just to show our users how you could add this feature - please do cross check with the original paper if you are seeking a direct replication. 

Conditions file
----------------

* top_text - word/phrase at top of screen.
* bottom_text - word/phrase at bottom of screen.
* probe_replaces - word/phrase the probe replaces.
* probe_direction - direction of probe.
* this_probe - < (left) or > (right)
* answer - key press to be made by the participant (z or m) 
* condition - neutral or exam - indicating the word type the probe replaces. 
* cue_y - the y coordinate of the probe (negative = lower, positive = upper). 

Data output
------------

* key_resp.rt - response time on each trial in seconds. 
* key_resp.corr - accuracy of key press responses (1 = correct, 0 = incorrect).

Use the column "condition" to separate response times and accuracy for neutral vs. exam related stimuli. 


References
-----------

Putwain, D.W, Langdale, H.C., Woods, K.A., Nicholson, L.J. (2011). Developing and piloting a dot-probe measure of attentional bias for test anxiety. Learning and Individual Differences, 21(4), 478-482. https://www.sciencedirect.com/science/article/abs/pii/S1041608011000161#s0060

MacLeod, C., Mathews, A. M., & Tata, P. (1986). Attentional bias in emotional disorders. Journal of Abnormal Psychology, 95, 15-20.
