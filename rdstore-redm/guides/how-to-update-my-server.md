# How to update my server

Keep your framework, artifacts and game build up to date. Update them in that order, and back up your server first.

## 1. Framework

{% stepper %}
{% step %}
#### Download the latest framework

[Popular RedM frameworks](https://forum.cfx.re/t/most-popular-frameworks-on-redm/5218823)
{% endstep %}

{% step %}
#### Replace the old folder

Remove your current framework folder and add the latest version. Don't merge the files.
{% endstep %}

{% step %}
#### Keep the folder name

Don't rename the framework folder. Renaming it can break scripts.
{% endstep %}
{% endstepper %}

<figure><img src="https://r2.fivemanage.com/e9ayQ4VVHnYGIcG9ROsZf/image.gif" alt=""><figcaption></figcaption></figure>

***

## 2. Artifacts

Artifacts are the server files. RedM uses the same FXServer builds as FiveM.

{% stepper %}
{% step %}
#### Remove the old artifacts

Delete your current `artifacts` folder.
{% endstep %}

{% step %}
#### Download the latest artifacts

* [Windows](https://runtime.fivem.net/artifacts/fivem/build_server_windows/master/)
* [Linux](https://runtime.fivem.net/artifacts/fivem/build_proot_linux/master/)
{% endstep %}

{% step %}
#### Extract

Extract the download as your new `artifacts` folder.
{% endstep %}
{% endstepper %}

<figure><img src="https://r2.fivemanage.com/e9ayQ4VVHnYGIcG9ROsZf/image2.gif" alt=""><figcaption></figcaption></figure>

***

## 3. Game build

Add this line to your `server.cfg`:

```
sv_enforceGameBuild 1491
```
