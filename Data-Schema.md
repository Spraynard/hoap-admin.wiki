# Data Schema

The database can store these entities and the attributes associated with them. Required fields and other notes are also noted.

## Program

| Attribute Name | Data Type | Required? | Validations |
| --- | --- | --- | --- |
| name | string (255 characters) | Y | - |

## Participant

| Attribute Name | Data Type | Required? | Validations | Notes |
| --- | --- | --- | --- | --- |
| first_name | string (100 characters) | Y | - | |
| last_name | string (100 characters) | Y | - | |
| dob | date | Y | - | |
| gender | pre-defined list (enum) | Y | - | |
| ethnicity | pre-defined list (enum) | N | - | |
| email | string (255 characters) | N | - | |
| phone | string (255 characters) | N | - | |
| county | string (255 characters) | N | - | |
| line_1 | string (255 characters) | N | - | |
| line_2 | string (255 characters) | N | - | |
| city | string (255 characters) | N | - | |
| state | string (255 characters) | N | - | |
| zip | string (100 characters) | N | - | | |
| ok_to_text | yes/no | Y | - | default 'false' | |
| last_grade_completed | pre-defined list (enum) | N | - | |
| employment_status | pre-defined list (enum) | N | - | |
| number_of_children | integer | N | - | |
| annual_income | decimal | N | - | |
| additional_services | long text | N | - | other programs participant receives |
| referrer | long text | N | - | agency/individual who referred participant/contact info |
| status | pre-defined list (enum) | Y | - | default 'applicant' |
| enrollment_date | date | N | - | |
| exit_date | date | N | - | |
| service_interest | string (512 characters) | N | - | list of services applicant is interested in when they sign up on web form |

