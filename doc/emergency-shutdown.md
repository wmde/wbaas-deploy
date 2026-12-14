# Emergency Actions

## Purpose
This document describes some actions that can fully or partially take Wikibase Cloud offline in case of some emergency. For example, if we discover a new security vulnerability that we feel is critical and we are unable to patch. It documents a few options that should be possible for any engineer to take.

## Possible Actions to take

### Block All traffic with the firewall
This is the most drastic action and leaves the sites unusable and without a clear error message to users. This is suitable if there is an issue in our ingress-nginx or if you are uncertain where some issue might exist.

All traffic to all services can be blocked with a Google firewall rule. This can be done by clicking buttons on the [Google Cloud Console Firewall Rules](https://console.cloud.google.com/net-security/firewall-manager/firewall-policies/list?project=wikibase-cloud) page.

Activate the `drop-all-traffic-2` rule. You can directly [navigate to this rule](https://console.cloud.google.com/net-security/firewall-manager/firewall-policies/details/drop-all-traffic-2?project=wikibase-cloud).

Click `edit`. Enable the rule. Click `save`.

<img width="500" height="120" alt="image" src="https://github.com/user-attachments/assets/353b191a-db9e-4830-91c0-2468fbeda0c1" />
<img width="300" height="112" alt="image" src="https://github.com/user-attachments/assets/8dfd1dfa-aad2-47e8-be79-1cd4e9b07615" />


### Block traffic at ingress-nginx
This action blocks all traffic but does leave the users with a readable error page. This is appropriate if you are not worried about the ingress but services behind it. e.g. a vulnerability in PHP.

Create, merge and deploy a PR like [#3335](https://github.com/wmde/wbaas-deploy/pull/3335).

### Shutdown a specific service
A specific service or services can be scaled to 0 replica if you are only worried about something specific. Create and merge a patch like [#3346](https://github.com/wmde/wbaas-deploy/pull/3346)

## Communicate
Make sure to communicate with the team including members of SCoT who are available to ensure the users are as informed as possible. Update [the status page](https://wmde.github.io/wikibase-cloud-status/) using the [git repository](https://github.com/wmde/wikibase-cloud-status/).
