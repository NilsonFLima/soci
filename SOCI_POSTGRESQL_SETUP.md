# Setting up SOCI with PostgreSQL

This document details the process of setting up the SOCI C++ Database Access Library with a PostgreSQL backend, building a working example, and troubleshooting common issues.

## Prerequisites

*   A C++ compiler (e.g., GCC)
*   CMake 3.10 or later
*   PostgreSQL server
*   `libpq-dev` (PostgreSQL C API development library)

## Installing PostgreSQL

1.  **Install PostgreSQL and `libpq-dev`:**

    ```bash
    sudo apt-get update
    sudo apt-get install -y postgresql postgresql-contrib libpq-dev
    ```

2.  **Start the PostgreSQL service:**

    ```bash
    sudo service postgresql start
    ```

3.  **Verify the service is running:**

    ```bash
    sudo service postgresql status
    ```

## Building and Installing the SOCI Library

1.  **Create a build directory:**

    ```bash
    mkdir build
    ```

2.  **Configure the build with CMake:**

    Enable the PostgreSQL backend and specify the build directory.

    ```bash
    cmake -DSOCI_POSTGRESQL=ON -B build -S .
    ```

3.  **Build the SOCI library:**

    ```bash
    cmake --build build
    ```

4.  **Install the SOCI library:**

    ```bash
    sudo cmake --install build
    ```

## Building the `connect` Example

The `connect` example demonstrates how to establish a database connection using SOCI.

1.  **Navigate to the `connect` example directory and create a build directory:**

    ```bash
    mkdir -p examples/connect/build
    ```

2.  **Configure and build the example:**

    ```bash
    cmake -B examples/connect/build -S examples/connect
    cmake --build examples/connect/build
    ```

## Running the `connect` Example

1.  **Create a PostgreSQL user and database:**

    ```bash
    sudo -u postgres psql -c "CREATE USER testuser WITH PASSWORD 'testpassword';"
    sudo -u postgres psql -c "CREATE DATABASE testdb OWNER testuser;"
    ```

2.  **Configure PostgreSQL authentication:**

    By default, PostgreSQL uses `peer` authentication for local connections, which can cause connection failures. You'll need to edit the `pg_hba.conf` file to use `md5` (password) authentication.

    a. **Find the `pg_hba.conf` file:**

    ```bash
    sudo -u postgres psql -c "SHOW hba_file;"
    ```

    b. **Edit the `pg_hba.conf` file:**

    Open the file (e.g., `/etc/postgresql/16/main/pg_hba.conf`) and change the following line:

    ```
    # "local" is for Unix domain socket connections only
    local   all             all                                     peer
    ```

    to:

    ```
    # "local" is for Unix domain socket connections only
    local   all             all                                     md5
    ```

    c. **Restart the PostgreSQL service:**

    ```bash
    sudo service postgresql restart
    ```

3.  **Run the `connect` example:**

    Run the executable with the connection string.

    ```bash
    ./examples/connect/build/connect "postgresql://dbname=testdb user=testuser password=testpassword"
    ```

    You should see the following output:

    ```
    Successfully connected to "postgresql://dbname=testdb user=testuser password=testpassword", using "postgresql" backend.
    ```

## Conclusion

This document provides a comprehensive guide to setting up and using the SOCI library with PostgreSQL. By following these steps, you should be able to successfully build and run your own SOCI-based applications.
