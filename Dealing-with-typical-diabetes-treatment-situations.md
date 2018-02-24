# Extended bolus, multiwave bolus
The OpenAPS algorithm does not support a parallel extended bolus or multiwave bolus. But a similar treatment can be achieved by the following alternatives:
* Before eating, on the **Actions tab** in AndroidAPS set as a temporary **Eating Soon** goal with target glucose 80 for several hours. The duration should be based on the interval you would chosse for an extended bolus. 
* Then use the **CALCULATOR** to enter the full carbs of the meal, but do not directly apply the values ​​suggested by the bolus calculator. If a multiwave-like bolus is to be delivered, input the carbohydrate share as a bolus. Depending on the meal, the algorithm now has to deliver a very high temporary basal rate to counteract the increase in blood sugar. Here, the safety limitation of the basal rate (Max IE / h, Maximum basal IOB) should be very carefully experimented with and, if necessary, temporarily changed. 

![Temporary goal](https://raw.githubusercontent.com/T-o-b-i-a-s/ComboLooping/master/resources/Temporary_Target.png)

* Alternatively, on the Actions tab in AndoidAPS a **profile change** can be made with the duration of the delayed bolus and an increased percentage. There is no need for another profile (eg in Nightscout). The correct percentage can be calculated from the average basal rate over the selected period and the amount of insulin needed. Thus, a desired extended bolus of 4 IU for 4 hours at a basal rate of 0.5 IU / h would require a temporary basal rate of 300% . 

![Temporäre Basalrate](https://raw.githubusercontent.com/T-o-b-i-a-s/ComboLooping/master/resources/Profile_Switch.png)

* IF you are tempted to just use the extended or multiwave bolus directly on the pump, AndroidAPS will penalize you wth disabling the closed loop for the next six hours to ensure that no excess insulin dosage is calculated.

![Disabled loop after multiwave bolus](https://raw.githubusercontent.com/T-o-b-i-a-s/ComboLooping/master/resources/Multiwave_Bolus.png)

# Alarms at bolus delivery
* If AndroidAPS detects that an identical bolus has already been given at the same minute, bolus delivery will be prevented with identical values. So just wait a moment and try to deliver the bolus again after two minutes.
* Background is a safety mechanism that continuously reads the pump's bolus history to correctly calculate insulin on board (IOB), even when a bolus is delivered directly from the pump. Here indistinguishable entries must be prevented. 

![Double bolus](https://raw.githubusercontent.com/T-o-b-i-a-s/ComboLooping/f9c56c930dc564c1649cd8e3764e077ffc02c5ef/resources/Doppelbolus.png)

* This mechanism is also responsible for a second cause of the error: If during the use of the bolus calculator another bolus is delivered via the pump and thereby the bolus history changes, the basis of the bolus calculation is wrong and the bolus is aborted. 

![Canceled bolus](https://raw.githubusercontent.com/T-o-b-i-a-s/ComboLooping/f9c56c930dc564c1649cd8e3764e077ffc02c5ef/resources/History_changed.png)


# Changing the cannula
* As opposed to the usual procedure, AndroidAAPS / Combo does not use the "prime infusion set" function of the pump, but fills the infusion set and cannula using a normal bolus, which does not appear in the bolus history. This has the advantage that it does not interrupt a currently running temporary basal rate.
* Thus, to change the cannula, first remove the old cannula and connect the new one, but do not insert it yet.
* On the **Actions tab** in the AndoidAPS, use the **PRIME/FILL** button to set the amount of insulin needed to fill the infusion set and start the priming. If the amount is not enough, repeat filling.
* Then insert the new cannula. 

# Changing the insulin cartridge
* The change of cartridge can not be done via AndroidAAPS, but must be carried out as before directly via the pump.
* Long press on Closed Loop on the Home screen of AndroidAAPS and select **Suspend Loop for 1h**
* Now disconnect the pump, deactivate the key lock, set the pump to stop and change the cartridge.
* Exchange the cartridge as you used to do and set a new cannula if necessary.
* Then press continue the loop by long pressing on **Suspended**. 

# Take off the pump
* By long pressing on **Closed Loop** on the home screen of AndroidAAPS, disconnect pump for the desired duration.
* Now the pump can be removed, the basal rate is set to 0%.
* After re-applying the pump, long-press **suspended** and select **Continue**. 
