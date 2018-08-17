These two files in shared/config @ED2 server are required with parameters:
### settings.yml
WOS:
  AUTH_CODE: xxxx
  regular_harvest_timeframe: nweek # default WoS symbolicTimeSpan (last n weeks) for weekly harvests
  source_url_prefix: xxxx
  redirect_url_prefix: xxxx
### local_env.yml
rather common setups the same as scholarsarchive, these are special for Easydeposit 2
# The Repository that ED2 will publish works to
REPOSITORY_URL: xxxx
REPOSITORY_SEARCH_URL: xxxx
REPOSITORY_ADMIN_SET_URL: xxxx
REPOSITORY_WORKFLOW_URL: xxxx
REPOSITORY_UPLOAD_URL: xxxx
REPOSITORY_AUTHENTICATION_TOKEN: xxxx
REPOSITORY_AUTHENTICATION_USERNAME: xxxx
REPOSITORY_PUBLISH_WORK_TYPE: xxxx
REPOSITORY_PUBLISH_ADMIN_SET_NAME: xxxx
REPOSITORY_PUBLISH_REQUIRES_WORKFLOW_APPROVAL: xxxx
REPOSITORY_PUBLISH_RIGHTS_STATEMENT: xxxx
REPOSITORY_PUBLISH_RESOURCE_TYPE: xxxx

ED2_EMAIL_FROM: xxxx
ED2_APPLICATION_HOST_NAME: xxxx
ED2_WOS_SEARCH_TERMS:
  - Oregon State University
  - Oregon State Univ

OSU_API_URL: xxxx
OSU_API_OAUTH2_TOKEN: xxxx
OSU_API_DIRECTORY_SEARCH: xxxx
OSU_API_CONSUMER_KEY: xxxx
OSU_API_CONSUMER_SECRET: xxxx
