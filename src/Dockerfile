FROM {{ spec.s2i_base }}{% if spec.base_image_tag %}:{{ spec.base_image_tag }}{% endif %}


# Apache HTTP Server image.
#
# Volumes:
#  * /var/www - Datastore for httpd
#  * {{ spec.log_path}} - Storage for logs when $HTTPD_LOG_TO_VOLUME is set
# Environment:
#  * $HTTPD_LOG_TO_VOLUME (optional) - When set, httpd will log into {{ spec.log_path}}

ENV HTTPD_VERSION={{ spec.version }} \
    HTTPD_SHORT_VERSION={{ spec.short }} \
    NAME=httpd

ENV SUMMARY="Platform for running Apache httpd ${HTTPD_VERSION} or building httpd-based application" \
    DESCRIPTION="Apache httpd ${HTTPD_VERSION} available as container, is a powerful, efficient, \
and extensible web server. Apache supports a variety of features, many implemented as compiled modules \
which extend the core functionality. \
These can range from server-side programming language support to authentication schemes. \
Virtual hosting allows one Apache installation to serve many different Web sites."

LABEL summary="${SUMMARY}" \
      description="${DESCRIPTION}" \
      io.k8s.description="${DESCRIPTION}" \
      io.k8s.display-name="Apache httpd ${HTTPD_VERSION}" \
      io.openshift.expose-services="8080:http,8443:https" \
      io.openshift.tags="builder,httpd,httpd-{{ spec.short }}" \
      name="{{ spec.img_name }}" \
{% if spec.license_terms %}
      com.redhat.license_terms="{{ spec.license_terms }}" \
{% endif %}
      com.redhat.component="{{ spec.redhat_component }}" \
      usage="s2i build https://github.com/sclorg/httpd-container.git --context-dir=examples/sample-test-app/ {{ spec.usage_image }} sample-server" \
      maintainer="SoftwareCollections.org <sclorg@redhat.com>"

EXPOSE 8080
EXPOSE 8443

RUN INSTALL_PKGS="{{ spec.pkgs }}" && \
{% if spec.prod == "rhel8" %}
    {{ spec.module_enable }} && \
{% endif %}
    dnf install -y --setopt=tsflags=nodocs ${INSTALL_PKGS} && \
    httpd -v | grep -qe "Apache/${HTTPD_VERSION}" && echo "Found VERSION ${HTTPD_VERSION}" && \
    dnf -y clean all --enablerepo='*'

ENV HTTPD_CONTAINER_SCRIPTS_PATH=/usr/share/container-scripts/httpd/ \
    HTTPD_APP_ROOT=${APP_ROOT} \
    HTTPD_CONFIGURATION_PATH=${APP_ROOT}/etc/httpd.d \
    HTTPD_MAIN_CONF_PATH=/etc/httpd/conf \
    HTTPD_MAIN_CONF_MODULES_D_PATH=/etc/httpd/conf.modules.d \
    HTTPD_MAIN_CONF_D_PATH=/etc/httpd/conf.d \
    HTTPD_TLS_CERT_PATH=/etc/httpd/tls \
    HTTPD_VAR_RUN=/var/run/httpd \
    HTTPD_DATA_PATH=/var/www \
    HTTPD_DATA_ORIG_PATH=/var/www \
    HTTPD_LOG_PATH=/var/log/httpd

COPY {{ spec.version }}/s2i/bin/ ${STI_SCRIPTS_PATH}
COPY {{ spec.version }}/root /

# Reset permissions of filesystem to default values
RUN /usr/libexec/httpd-prepare && rpm-file-permissions

USER 1001

CMD ["/usr/bin/run-httpd"]
