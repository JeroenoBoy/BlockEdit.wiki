First, we are going to give you a detailed example of the API and what each part does.
(used fill)
```
#Setting the ID, so its unique
set {_id} to "BE-Fill-%random integer between 1 and 999999999%"
#Starting the process, {_R} is for errors, if not set. no errors
set {_R} to BE_Fill([stone,wool], {_loc1}, {_loc2}, {_id})
if {_r} is not set:
	
	#Info for the total amount of blocks
	set {_total} to BE_IdInfo({_id}, "totalBlocks")
	#Info to check if its finished, this should be "false" at this point
	set {_finished} to BE_IdInfo({_id}, "finished")
	
	#While loop, it should be close to beeing in sync with the function
	while {_finished} is false:
		#this is so it won't lagg the server out
		wait 1 tick

		if difference between {_then} and now > 5 seconds:
			#Message to check the amount of blocks, this isnt needed though
			set {_blocks} to BE_IdInfo({_id}, "blocks")
			message "blocks left: &c%{_blocks}%"
			set {_then} to now

		#To check if its finished, again
		set {_finished} to BE_IdInfo({_id}, "finished")


	#To notify if it finished
	message "Finished placing blocks"


else:
	For debugging the error
	message "Failed tue to %{_R}%"
```