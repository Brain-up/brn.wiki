https://awclub.atlassian.net/wiki/spaces/EPMLABSBRN/pages/4489236/Detail+daily+statistic

Detail daily statistic

data class UserDailyDetailStatisticsDto(

/** Name of series */
var seriesName: String,

/** Count of unique done exercises. */
var uniqueDoneExercises: Int,

 /** Repetiotion count of done exercises */
var repeatitionExercisesCount: Int,

/** Count of success exercise from first time */
var doneExercisesSuccessfullyFromFirstTime: Int,

/** Count listened words in a day*/
var listenWordsCount: Int
)

 

Technical info about calculation.

1. uniqueDoneExercises - count of unique records by key exerciseIds in input data. 

2. repeatitionExercisesCount - count of repetitions of done exercises. 

may be calculation countOfAllStudyHistoriesInADay minus doneExercisesSuccessfullyFromFirstTime

3. listenWordsCount in one Exercise - it is actually count of resources which are linked to done exercises tasks.

4. doneExercisesSuccessfullyFromFirstTime -  count of exercises with one StudyHistory record in input data.