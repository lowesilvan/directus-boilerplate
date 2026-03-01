FROM directus/directus:11.15.4

MAINTAINER Lowe Mbonda

COPY schema /directus/schema/
COPY extensions /directus/extensions
COPY templates/email /templates

CMD ["sh", "./schema/start.sh"]