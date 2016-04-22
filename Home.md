## Documentation
Official Black Duck documentation:

1.4.0 - https://github.com/blackducksoftware/integration-all/blob/master/Hub_TeamCity_1.4.0.pdf

## Release Notes:
### 1.4.0

New Features
l Failure conditions based on the policy API support are now available:
o You can configure the failure condition based on policy through the UI.
o The build fails if there are any counts regarding policy violations.
o The build logs the policy counts.
o A version of the Hub that does not support the policy API logs that it is not compatible for
the policy API.
o The build passes even if the policy failure condition is not configured.
Issues Fixed
l Addressed an issue wherein project scan failure conditions now wait for the Bill of Materials to be
updated.
l Addressed an issue wherein duplicate scan targets were not validated.
l Addressed an issue wherein TeamCity builds were failing if the target already existed.
l If an authenticated proxy server has been configured, then all communicati