https://awclub.atlassian.net/wiki/spaces/EPMLABSBRN/pages/4489236/Detail+daily+statistic

Detail daily statistic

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