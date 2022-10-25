Kotlin & JPA work together (https://www.baeldung.com/kotlin/jpa)
1. To use JPA, the **entity classes need a constructor without parameters**.
By default, the Kotlin classes don’t have it, and to generate them we’ll need to use the [jpa-plugin](https://kotlinlang.org/docs/reference/compiler-plugins.html#jpa-support) kotlin-maven-noarg
2. Make sure to place the **id** attribute in last place as it is optional and auto-generate.
3. **We do not use Kotlin Data Classes as JPA entities**.
This is mostly because of the complex interactions between the JPA world and those default implementations provided by the Kotlin compiler for each data class.
4. Entity example2
/** Name of series */
val seriesName: String,

/** Count of all done exercises. */
val allDoneExercises: Int,

/** Count of unique done exercises. */
val uniqueDoneExercises: Int,

/** Count of success exercise from first time */
val doneExercisesSuccessfullyFromFirstTime: Int,

/** Repeated exercises count */
val repeatedExercises: Int,

/** Count listened words in a day*/
val listenWordsCount: Int
<{
@Entity
class Person(
    @Column(nullable = false)
    val name: String,
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    val id: Int?=null,
)
}>
## 1. GithubUser: // users which are getting by auto job from our github project
* id: number
* login: string
* name: string
* email: string
* avatarUrl: string
* bio: string
* company: string
* contributions: number

## 2. Contributor: // our project contributors: developers (are getting from github repo), surdo/speech specialists which are adding in admin application
* id: number
* name: string
* description: string
* company: string
* name_en: string
* description_en: string
* company_en: string
* type [DEVELOPER, SPECIALIST,DESIGNER, QA, OTHER]
* picture_url: string
* github_user_id // link to GitHubUser
* active: boolean [true, false]
* contribution: int // how much tasks/contribution efforts were done
* contacts // List of contacts (should get from Contact table)

## 3. Contact
* id: number
* type: [EMAIL, PHONE, TELEGRAM]
* value: string
* contributor_id // link to Contributor

===============================

## 4. Detail daily statistic

package com.epam.brn.dto.statistic
data class UserDailyDetailStatisticsDto(

    /** Name of series */
    val seriesName: String,

    /** Count of all done exercises. */
    val allDoneExercises: Int,

    /** Count of unique done exercises. */
    val uniqueDoneExercises: Int,

    /** Count of success exercise from first time */
    val doneExercisesSuccessfullyFromFirstTime: Int,

    /** Repeated exercises count */
    val repeatedExercises: Int,

    /** Count listened words in a day*/
    val listenWordsCount: Int
) 

Technical info about calculation.
1. uniqueDoneExercises - count of unique records by key exerciseIds in input data. 
2. repeatedExercises- count of repetitions of done exercises. 
may be calculation countOfAllStudyHistoriesInADay minus doneExercisesSuccessfullyFromFirstTime
3. listenWordsCount in one Exercise - it is actually count of resources which are linked to done exercises tasks.
4. doneExercisesSuccessfullyFromFirstTime -  count of exercises with one StudyHistory record in input data.