## CLI Font Size and Table Formatting

The `tabulate` package is used to format output, and it is expected the user will be ssh'ing into
their Pi, using a laptop, or desktop monitor. If using a small monitor, or the RaspberryPi touch
screen, experiment with reducing your font-size until the ouput is displayed properly.

## `Python3.7` and `eventlet`

At times, when loading the web page, you may receive a 500 error. This is due to a known issue with `eventlet` and Python3.7. Fortunately, clicking the "Refresh Marketplace" button on the "Marketplace" tab will retrieve the data, and allow the web app to resume normal functionality. If that doesn't solve the issue, execute `mmpm -f` from terminal to refresh the database, then reload the web page.

The exception that causes this issue is `TypeError: wrap_socket() got an unexpected keyword argument '_context'`. For the time being, you can ignore it, as it is extremely infrequent.
