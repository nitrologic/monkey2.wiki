_[[mojox:|mojox]]:[[mojox|mojox]].RequestOkay_
##### Function RequestOkay:[[monkey:monkey.types.Bool|Bool]]( message:[[monkey:monkey.types.String|String]]="Are you sure you want to do this?",title:[[monkey:monkey.types.String|String]]="Okay?",yesButton:[[monkey:monkey.types.String|String]]="Okay",noButton:[[monkey:monkey.types.String|String]]="Cancel" )
Runs a simple 'okay/cancel' dialog.

Returns true if the user selects 'Okay', else false.

This function must not be called from the main fiber.
