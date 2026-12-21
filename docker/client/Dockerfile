FROM node:24.23.0@sha256:9a870218441ce75f25e49dff2ab2a8eefd47004b77da810b4b51986adf4cffcc

RUN  apt-get update && apt-get upgrade -y -qq && \
     apt-get install -y -qq --no-install-recommends wget git curl jq

RUN mkdir /rundeck-cli
COPY rundeck-cli /rundeck-cli
COPY project /rundeck-cli/projects
COPY import.yml /rundeck-cli
COPY acls /rundeck-cli/acls

WORKDIR /rundeck-cli

COPY scripts ./scripts
RUN chmod +x ./scripts/init.sh

RUN npm install

CMD ./scripts/init.sh
