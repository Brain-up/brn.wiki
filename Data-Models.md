Kotlin & JPA work together (https://www.baeldung.com/kotlin/jpa)
1. To use JPA, the entity classes need a constructor without parameters.
By default, the Kotlin classes don’t have it, and to generate them we’ll need to use the [jpa-plugin](https://kotlinlang.org/docs/reference/compiler-plugins.html#jpa-support) kotlin-maven-noarg
2.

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