Kotlin data class and Bean validation: @NotNull on Long fields does not work 
as described here https://stackoverflow.com/questions/49896933/kotlin-data-class-and-bean-validation-notnull-on-long-fields-does-not-work

so we use instead of 

`@NotNull`
`var someInt: Int,`

@field:NotNull
var someInt: Int?,

By making the field nullable, you're allowing it to be constructed, so that the JSR 303 validation can run on the object.
As validator doesn't run until the object is constructed.``