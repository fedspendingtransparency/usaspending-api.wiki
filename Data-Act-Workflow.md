The Data Act Workflow is the management and transfer of agency data through several interconnected systems leading to USASpending.gov.

# The Workflow
![Data Act Workflow Diagram](https://www.gao.gov/assets/extracts/83bf747b7b26f26945e6953496b555f3/rId18_image2.png)

***

* Agencies report their spending through the [Data Broker](Data Broker) application through [DABS Submissions](DABS). The Data Broker enforces validations of the data via the [GSDM](GSDM) to ensure the data is accurate. The validated submission data then gets stored in the Data Broker database available to be processed the following night.
* A [pipeline](nightly-pipeline) runs every night, pulling the latest agency data from the Data Broker (along with other relevant external data) and processes it all in its own database. As the data gets processed, the website [USASpending](USASpending) surfaces the new agency data for public consumption.

### See also
* [Broker](Broker)
* [DABS Submissions](DABS)
* [DAIMS](DAIMS)
* [Nightly Pipeline](Nightly-Pipeline)
* [USASpending](USASpending)