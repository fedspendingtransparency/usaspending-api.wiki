The Data Act is enforced through a workflow of several interconnected systems with the main flow being:
* Agencies report their spending through the [Broker](Broker) application through [DABS Submissions](DABS). The Broker enforces validations of the data via the [DAIMS Schema](DAIMS) to ensure the data is accurate. The submission data gets stored in the Broker database available to be processed the following night.
* A [pipeline](nightly-pipeline) runs every night, pulling the latest agency data from the Broker (along with other relevant external data) and processes it all in its own database. As the data gets processed, the website [USASpending.gov](USASpending.gov) surfaces the new agency data for public viewing.

See also:
* [Broker](Broker)
* [DABS Submissions](DABS)
* [DAIMS](DAIMS)
* [Nightly Pipeline](Nightly-Pipeline)
* [USASpending.gov](USASpending.gov)