# yc init

0. Initializing. [Link](https://cloud.yandex.com/en-ru/docs/cli/operations/install-cli)

    ```
    curl -sSL https://storage.yandexcloud.net/yandexcloud-yc/install.sh | bash
    exit
    yc init
    ```

1. Creating VM.

    ```
    yc compute instance create \
        --name pg-node \
        --ssh-key ~/.ssh/id_rsa.pub \
        --create-boot-disk image-folder-id=standard-images,image-family=ubuntu-2404-lts,size=100,auto-delete=true \
        --network-interface subnet-name=default-ru-central1-a,nat-ip-version=ipv4 \
        --memory 16G \
        --cores 4 \
        --zone ru-central1-a \
        --hostname pg-node
    ```




# clickhouse + kafka on YC

1. Creating Managed Service Kafka Cluster in Yandex Cloud [link_1](https://cloud.yandex.com/en-ru/services/managed-kafka), [link_2](https://cloud.yandex.com/en-ru/docs/managed-kafka/quickstart#cluster-create).

2. Creating topics for read/write [link](https://cloud.yandex.com/en-ru/docs/managed-kafka/quickstart#topic-create).

3. Creating user and granting him rights on topics [link](https://cloud.yandex.com/en-ru/docs/managed-kafka/quickstart#account-create).

4. Go to the VM (having previously created it, or continue working on a personal device), install the necessary certificates and libraries.
    
    ```
    mkdir -p /usr/local/share/ca-certificates/Yandex && \
    wget "https://storage.yandexcloud.net/cloud-certs/CA.pem" \
    --output-document /usr/local/share/ca-certificates/Yandex/YandexInternalRootCA.crt && \
    chmod 0655 /usr/local/share/ca-certificates/Yandex/YandexInternalRootCA.crt

    sudo apt update && sudo apt install --yes kafkacat
    ```

5. Check whether it is possible to write and read data from/to the topic. [More about the connection](https://cloud.yandex.ru/docs/managed-kafka/operations/connect).

    ```
    kafkacat -C \
         -b host:port \
         -t topic_names \
         -X security.protocol=SASL_SSL \
         -X sasl.mechanism=SCRAM-SHA-512 \
         -X sasl.username="user_login" \
         -X sasl.password="user_password" \
         -X ssl.ca.location=/usr/local/share/ca-certificates/Yandex/YandexInternalRootCA.crt -Z -K:

    echo "test message" | kafkacat -P \
        -b host:port \
        -t topic_names\
        -k key \
        -X security.protocol=SASL_SSL \
        -X sasl.mechanism=SCRAM-SHA-512 \
        -X sasl.username="user_login" \
        -X sasl.password="user_password" \
        -X ssl.ca.location=/usr/local/share/ca-certificates/Yandex/YandexInternalRootCA.crt -Z
    ```

6. Installing and setting up ClickHouse.
    [Initials] (https://github.com/AlexeyFerum/teaching_time/wiki/Clickhouse-init-tutorial)

    ```
    <!-- adding kafka config -->
    sudo su
    nano /etc/clickhouse-server/config.d/kafka.xml
        
        <clickhouse>
            <kafka>
                <sasl_username>user</sasl_username>
                <sasl_password>password</sasl_password>
                <security_protocol>sasl_ssl</security_protocol>
                <sasl_mechanisms>SCRAM-SHA-512</sasl_mechanisms>
                <enable_ssl_certificate_verification>false</enable_ssl_certificate_verification>
            </kafka>
        </clickhouse>

    <!-- and authorize any certificates for the clickhouse -->
    nano /etc/clickhouse-server/config.xml
        
        ...
        <invalidCertificateHandler>
            <!-- The server, in contrast to the client, cannot ask about the certificate >
                    The only reasonable option is to reject.
            -->
            <name>AcceptCertificateHandler</name>
        </invalidCertificateHandler>
        ...
        <invalidCertificateHandler>
            <!-- Use for self-signed: <name>AcceptCertificateHandler</name> -->
            <name>AcceptCertificateHandler</name>
        </invalidCertificateHandler>
        ...
    ```

7. Create entities at the SQL level.
    
    ```
    CREATE TABLE kafka_test
    (
        message String
    )
    ENGINE = MergeTree 
    ORDER BY message;


    CREATE TABLE kafka_test_queue
    (
        message String
    )
    ENGINE = Kafka
    SETTINGS 
        kafka_broker_list = 'host:port', 
        kafka_topic_list = 'topic', 
        kafka_group_name = 'username', 
        kafka_format = 'CSV', 
        kafka_num_consumers = 1, 
        kafka_skip_broken_messages = 10,
        kafka_thread_per_consumer = 0;

    CREATE MATERIALIZED VIEW kafka_test_queue_mv TO kafka_test 
    ( 
        message String 
    ) AS SELECT message FROM kafka_test_queue;
    ```

8. Write a test message (as we did earlier, in the console) to the Kafka topic and check if the data is present in the CH entity.
    
    Examples:
    ```
    kafkacat -C \
            -b rc1a-rm6ac1j8dj7bb5ik.mdb.yandexcloud.net:9091 \
            -t zheleznoy-ch-in \
            -X security.protocol=SASL_SSL \
            -X sasl.mechanism=SCRAM-SHA-512 \
            -X sasl.username="ch-zheleznoy" \
            -X sasl.password="clickhouse" \
            -X ssl.ca.location=/usr/local/share/ca-certificates/Yandex/YandexInternalRootCA.crt -Z -K:

    echo "test message" | kafkacat -P \
        -b rc1a-rm6ac1j8dj7bb5ik.mdb.yandexcloud.net:9091 \
        -t zheleznoy-ch-in \
        -k key \
        -X security.protocol=SASL_SSL \
        -X sasl.mechanism=SCRAM-SHA-512 \
        -X sasl.username="ch-zheleznoy" \
        -X sasl.password="clickhouse" \
        -X ssl.ca.location=/usr/local/share/ca-certificates/Yandex/YandexInternalRootCA.crt -Z
    ```




# postgres

1. Install the necessary certificates and libraries.

    ```
    sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'

    wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -

    sudo apt-get update
    sudo apt-get -y install postgresql

    sudo pg_lsclusters 
    ```

2. Open access to the outside world and reboot the cluster.

    ```
    sudo nano /etc/postgresql/18/main/pg_hba.conf

        host    all             all              0.0.0.0/0                       trust
        host    all             all              ::/0                            trust

    sudo nano /etc/postgresql/18/main/postgresql.conf
        
        listen_addresses = '*'

    sudo pg_ctlcluster 18 main restart
    ```

3. Loading test data. [Source](https://postgrespro.com/docs/postgrespro/10/demodb-bookings-installation.html).
    ```
    wget https://edu.postgrespro.com/demo-big-en.zip
    sudo apt-get install unzip
    sudo unzip demo-big-en.zip -d /tmp/datasets/
    sudo -u postgres psql -f /tmp/datasets/demo-big-en-20170815.sql
    ```




# airbyte

1. Install Docker. [Source](https://docs.docker.com/engine/install/ubuntu/).

2. Fork repository and run .sh file

    ```
    <!-- clone Airbyte from GitHub -->
    git clone --depth=1 https://github.com/airbytehq/airbyte.git

    <!-- switch into Airbyte directory -->
    cd airbyte

    <!-- start Airbyte -->
    ./run-ab-platform.sh
    ```

3. In browser, visit http://localhost:8000 (or apply your hostname/ip address). 
    ### default logopass - airbyte : password
    