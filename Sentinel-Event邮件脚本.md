```
#!/bin/sh
#redis-notify.sh

MAIL_FROM="example@address.com"
MAIL_TO="elv@163.com"
if [ $# = 2 ]; then
if [ ${1} = "+sdown" ]; then
description=${2}
if [ ${description:0:5} = "slave" ||  ${description:0:5} = "master"]; then
mail_subject="Redis server - ${description%:*} has down."
down_ip=${description%@*}
mail_body=`cat << EOB
Hi developers,

    Reidis server <${down_ip}> has down, please immediately check.
    
Notification,
Redis Sentinel
EOB`
echo "${mail_body}" | mail -r "${MAIL_FROM}" -s "${mail_subject}" "${MAIL_TO}"
fi
fi
fi

```