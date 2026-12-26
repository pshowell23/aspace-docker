# External Solr for the 3.x line. Build context is solr/. The jars are shared; the
# schema and config come from solr/<ASPACE_VERSION>/ because they differ between releases.
FROM solr:8.11.1

ARG ASPACE_VERSION
COPY --chown=solr:solr lib/ ${ASPACE_VERSION}/ \
    /opt/solr/server/solr/configsets/archivesspace/conf/
