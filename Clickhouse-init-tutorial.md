# creating yandex cloud VM
    yc compute instance create \
        --name clickhouse-node \
        --ssh-key ~/.ssh/id_rsa.pub \
        --create-boot-disk image-folder-id=standard-images,image-family=ubuntu-2004-lts,size=100,auto-delete=true \
        --network-interface subnet-name=default-ru-central1-a,nat-ip-version=ipv4 \
        --memory 16G \
        --cores 4 \
        --zone ru-central1-a \
        --hostname clickhouse-node


# installiing clickhouse
    grep -q sse4_2 /proc/cpuinfo && echo "SSE 4.2 supported" || echo "SSE 4.2 not supported"
    
    sudo apt-get update
    sudo apt-get install -y apt-transport-https ca-certificates dirmngr

    sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 8919F6BD2B48D754

    echo "deb https://packages.clickhouse.com/deb stable main" | sudo tee \
        /etc/apt/sources.list.d/clickhouse.list

    sudo apt-get update

    sudo apt-get install -y clickhouse-server clickhouse-client

# initiating and connecting to clickhouse
    sudo service clickhouse-server start
    sudo service clickhouse-server status

    clickhouse-client # or "clickhouse-client --password" if you've set up a password.

# adding sample dataset
    CREATE TABLE trips (
        trip_id             UInt32,
        pickup_datetime     DateTime,
        dropoff_datetime    DateTime,
        pickup_longitude    Nullable(Float64),
        pickup_latitude     Nullable(Float64),
        dropoff_longitude   Nullable(Float64),
        dropoff_latitude    Nullable(Float64),
        passenger_count     UInt8,
        trip_distance       Float32,
        fare_amount         Float32,
        extra               Float32,
        tip_amount          Float32,
        tolls_amount        Float32,
        total_amount        Float32,
        payment_type        Enum('CSH' = 1, 'CRE' = 2, 'NOC' = 3, 'DIS' = 4, 'UNK' = 5),
        pickup_ntaname      LowCardinality(String),
        dropoff_ntaname     LowCardinality(String)
    )
    ENGINE = MergeTree
    PRIMARY KEY (pickup_datetime, dropoff_datetime);
    
    INSERT INTO trips
    SELECT
        trip_id,
        pickup_datetime,
        dropoff_datetime,
        pickup_longitude,
        pickup_latitude,
        dropoff_longitude,
        dropoff_latitude,
        passenger_count,
        trip_distance,
        fare_amount,
        extra,
        tip_amount,
        tolls_amount,
        total_amount,
        payment_type,
        pickup_ntaname,
        dropoff_ntaname
    FROM s3(
        'https://datasets-documentation.s3.eu-west-3.amazonaws.com/nyc-taxi/trips_{0..2}.gz',
        'TabSeparatedWithNames'
    );

# changing config files
    sudo nano /etc/clickhouse-server/users.xml
You should uncomment line `<access_management>1</access_management>` for obtaining an ability to create users and grant rights to them
    <!-- Settings profile for user. -->
            <profile>default</profile>

            <!-- Quota for user. -->
            <quota>default</quota>

            <!-- User can create other users and grant rights to them. -->
            <access_management>1</access_management>
        </default>
    </users>

For external access change file `config.xml`. 

    sudo nano /etc/clickhouse-server/config.xml
Uncomment and change two `<listen_host></listen_host>` blocks.

    ...
    Listen specified address.
    ...

    <listen_host>0.0.0.0</listen_host>

    <!-- Same for hosts without support for IPv6: -->
    <listen_host>0.0.0.0</listen_host>

    <!-- Default values - try listen localhost on IPv4 and IPv6. -->