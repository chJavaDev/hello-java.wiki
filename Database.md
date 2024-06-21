Oracle anon procedure to query all constraint and drop
```
DECLARE
    -- Variables to store table name and constraint information
    v_table_name      VARCHAR2(255) := 'YOUR_TABLE_NAME';  -- Replace 'YOUR_TABLE_NAME' with your actual table name
    v_constraint_name VARCHAR2(255);
    v_constraint_type VARCHAR2(1);
    v_sql_stmt        VARCHAR2(1000);

    -- Cursor to select constraints on the table
    CURSOR constraint_cursor IS
        SELECT constraint_name, constraint_type
        FROM user_constraints
        WHERE table_name = UPPER(v_table_name);
BEGIN
    -- Open the cursor and loop through each constraint
    OPEN constraint_cursor;
    LOOP
        FETCH constraint_cursor INTO v_constraint_name, v_constraint_type;
        EXIT WHEN constraint_cursor%NOTFOUND;

        -- Construct the SQL statement to drop the constraint
        v_sql_stmt := 'ALTER TABLE ' || v_table_name || ' DROP CONSTRAINT ' || v_constraint_name;

        -- Log the SQL statement for debugging purposes (optional)
        DBMS_OUTPUT.PUT_LINE(v_sql_stmt);

        -- Execute the SQL statement to drop the constraint
        EXECUTE IMMEDIATE v_sql_stmt;
    END LOOP;

    -- Close the cursor
    CLOSE constraint_cursor;

    -- Output completion message
    DBMS_OUTPUT.PUT_LINE('All constraints on table ' || v_table_name || ' have been dropped.');
EXCEPTION
    WHEN OTHERS THEN
        -- Handle exceptions and output error message
        DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
END;
/
```
***
```
-- Enable dynamic SQL block
CALL SYSCS_UTIL.SYSCS_SET_RUNTIMESTATISTICS(1);

-- Declare a block for our procedure
BEGIN
    -- Variables to hold table name and cursor for constraints
    DECLARE table_name VARCHAR(128);
    DECLARE constraint_name VARCHAR(128);
    DECLARE constraint_type CHAR(1);
    DECLARE sql_stmt VARCHAR(1024);
    DECLARE done INT DEFAULT 0;

    -- Set the table name (replace 'YOUR_TABLE_NAME' with the actual table name)
    SET table_name = 'YOUR_TABLE_NAME';

    -- Cursor to fetch all constraints for the specified table
    DECLARE constraint_cursor CURSOR FOR
        SELECT C.CONSTRAINTNAME, C.TYPE
        FROM SYS.SYSCONSTRAINTS C
        JOIN SYS.SYSTABLES T ON C.TABLEID = T.TABLEID
        WHERE T.TABLENAME = UPPER(table_name);

    -- Handler to exit the loop when no more rows are found
    DECLARE CONTINUE HANDLER FOR NOT FOUND SET done = 1;

    -- Open the cursor
    OPEN constraint_cursor;

    -- Loop through all constraints
    LOOP
        FETCH constraint_cursor INTO constraint_name, constraint_type;
        IF done = 1 THEN
            LEAVE LOOP;
        END IF;

        -- Construct the DROP CONSTRAINT statement
        SET sql_stmt = 'ALTER TABLE ' || table_name || ' DROP CONSTRAINT ' || constraint_name;

        -- Print the statement (optional for debugging)
        CALL SYSCS_UTIL.SYSCS_PRINT_STATISTICS();

        -- Execute the constructed SQL statement
        EXECUTE IMMEDIATE sql_stmt;

        -- Print the executed SQL statement (optional)
        CALL SYSCS_UTIL.SYSCS_PRINT_STATISTICS();
    END LOOP;

    -- Close the cursor
    CLOSE constraint_cursor;

    -- Output completion message
    CALL SYSCS_UTIL.SYSCS_PRINT_STATISTICS();
END;
```