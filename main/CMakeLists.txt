idf_component_register(SRCS "softap_sta.c"
                    INCLUDE_DIRS "."
                    REQUIRES esp_wifi esp_event nvs_flash esp_netif lwip esp_http_server)
