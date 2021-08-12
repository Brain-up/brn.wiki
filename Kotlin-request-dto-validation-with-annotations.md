Kotlin data class and Bean validation: @NotNull on Long fields does not work 
as described here https://stackoverflow.com/questions/49896933/kotlin-data-class-and-bean-validation-notnull-on-long-fields-does-not-work

so we use instead of 
<code>
@NotNull
var someInt: Int,

@field:NotNull
var someInt: Int?,