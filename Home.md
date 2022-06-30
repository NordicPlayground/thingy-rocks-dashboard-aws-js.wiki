# Overview
Documentation for ThingyWorld can be found on these pages
- [version 1](https://projecttools.nordicsemi.no/confluence/pages/viewpage.action?spaceKey=IRIS&title=ThingyWorld) - background and motivation
- [version 2 (current)](https://projecttools.nordicsemi.no/confluence/display/IRIS/ThingyWorld+v2)


JIRA Project board [here](https://projecttools.nordicsemi.no/jira/secure/RapidBoard.jspa?rapidView=10939&projectKey=IRIS&view=planning&selectedIssue=IRIS-4043&issueLimit=100)

# Architecture 

<img width="670" alt="image" src="https://user-images.githubusercontent.com/16656834/176778519-749ae550-1387-4803-906e-a214c2384aa6.png">


Thingyworld relies on devices registered on an existing nRFCloud account using an apikey. We use the apikey of a viewer account that is a member of the administrator account so read only operations are permitted. Credentials to access these accounts can be found on the AWS prod account in the SSM parameter store: 
- [ThingyWorldCredentialsViewer](https://us-east-1.console.aws.amazon.com/systems-manager/parameters/ThingyWorldCredentialsViewer/description?region=us-east-1&tab=Table#list_parameter_filters=Name:Contains:Thingy) - Viewer account, thingyworld should be using the apikey from here
- [ThingyWorldCredentials](https://us-east-1.console.aws.amazon.com/systems-manager/parameters/ThingyWorldCredentials/description?region=us-east-1&tab=Table#list_parameter_filters=Name:Contains:Thingy) - Admin account, devices should be registered here. Do not use the apikey from here

The original project is written in HTML, SCSS, vanilla JS and uses an external Cesium JS library. Cesium JS is an open source library for creating 3D world globe environments. We use this to display Thiny91s around the world. Cesium JS is open source but we use [Cesium Ion] (https://cesium.com/platform/cesium-ion/) to store geospatial content. Think of the content as the type of terrain information you want to show from the provider you choose from (google maps, bing maps, native Cesium maps, etc.). This project has a Cesium Ion account that can be accessed by going [here](https://cesium.com/ion/signin). Get the credential information from the AWS SSM store in prod [here](https://us-east-1.console.aws.amazon.com/systems-manager/parameters/ThingyWorldCesium/description?region=us-east-1&tab=Table#list_parameter_filters=Name:Contains:Cesium), under the parameter name ThingyWorldCesium. After filling in the credentials and logging in click on `My Assets` to see the registered geospatial content the project uses. For the project to access the content it needs an access token. In the same account click on `Access Tokens`. It should display the access token, an option to generate a new token, token scope, and token usage. More information on the access token can be found [here](https://cesium.com/learn/ion/cesium-ion-access-tokens/).

# Current State of ThingyWorld (as of 06/30/2022)
The master branch ([d7824d9](https://github.com/nRFCloud/thingy-world-app/commit/d7824d9e86668c4bb5ed9eeac899cefae2ecdf76)) is currently what is deployed to thingyworld.nrfcloud.com. The contents of the build are deployed to the S3 bucket ([thingyworld.nrfcloud.com](https://s3.console.aws.amazon.com/s3/buckets/thingyworld.nrfcloud.com?region=us-east-1&tab=objects)) found on the AWS production account.

A work in progress port of the project over to react can be found on this [branch](https://github.com/nRFCloud/thingy-world-app/tree/weaver/react-port). Remaining is to make the globe zoom to a device once it is selected. 


# Deployment

To deploy a new build of master:
- Run `npm run build`
- Validate that everything is working from expected by running it locally `npm run local` (remember you'll need your environmental variables set)
- Copy all the contents in the build file into the S3 bucket (thingyworld.nrfcloud.com) on prod.
