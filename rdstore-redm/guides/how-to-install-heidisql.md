# How to install HeidiSQL

{% embed url="https://www.youtube.com/watch?v=6QCx0ayBLUQ" %}

## Install MariaDB

{% stepper %}
{% step %}
### Download MariaDB

Get the recommended stable version for your operating system from the [official MariaDB website](https://mariadb.org/download/).
{% endstep %}

{% step %}
### Run the installer

Open the downloaded file and accept the terms.
{% endstep %}

{% step %}
### Configure it

* **Components:** select "MariaDB Server" and "Command Line Tools".
* **User setup:** set a password for the `root` user and keep it somewhere safe.
* **Port:** keep the default `3306` unless another service uses it.
{% endstep %}

{% step %}
### Finish

Follow the remaining steps. MariaDB is installed as a service and starts automatically.
{% endstep %}
{% endstepper %}

***

## Install HeidiSQL

{% stepper %}
{% step %}
### Download HeidiSQL

Get the latest Windows version from the [official HeidiSQL website](https://www.heidisql.com/download.php).
{% endstep %}

{% step %}
### Run the installer

Open the downloaded file and follow the steps.
{% endstep %}

{% step %}
### Create a connection

Open HeidiSQL and click **New**.

<details>

<summary><strong>Connection settings</strong></summary>

* **Network type:** MySQL (TCP/IP)
* **Hostname/IP:** localhost (or your server's IP)
* **User:** root
* **Password:** the one you set during the MariaDB installation
* **Port:** 3306 (or your configured port)

Click **Save**, then **Open**.

</details>
{% endstep %}
{% endstepper %}
