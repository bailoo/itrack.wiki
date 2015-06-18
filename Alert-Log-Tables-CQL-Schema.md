#CQL Schema for Alert Log Tables

    CREATE TABLE speedalert(
      imei ascii,
      date ascii,
      dtime timestamp,
      stime timestamp,
      speed float,
      location ascii,
      latitude ascii,
      longitude ascii,
      roadid ascii,
      logtime timestamp,
      PRIMARY KEY ((imei, date), dtime))
      WITH CLUSTERING ORDER BY (dtime DESC);
    create index speedalert_roadid on speedalert(roadid);


    CREATE TABLE turnalert(
      imei ascii,
      date ascii,
      dtime timestamp,
      stime timestamp,
      speed float,
      angle float,
      location ascii,
      latitude ascii,
      longitude ascii,
      roadid ascii,
      logtime timestamp,
      PRIMARY KEY ((imei, date), dtime))
      WITH CLUSTERING ORDER BY (dtime DESC);
    create index turnalert_roadid on turnalert(roadid);


    CREATE TABLE nightlog(
      imei ascii,
      date ascii,
      starttime timestamp,
      start_latitude ascii,
      start_longitude ascii,
      start_location ascii,
      endtime timestamp,
      end_latitude ascii,
      end_longitude ascii,
      end_location ascii,
      travel_duration long,
      avgspeed float,
      distance float,
      maxspeed float,
      alerttime timestamp,
      logtime timestamp,
      PRIMARY KEY ((imei, date), starttime))
      WITH CLUSTERING ORDER BY (starttime DESC);


    CREATE TABLE distancelog(
      imei ascii,
      date ascii,
      starttime timestamp,
      endtime timestamp,
      avgspeed float,
      distance float,
      maxspeed float,
      alerttime timestamp,
      logtime timestamp,
      PRIMARY KEY ((imei, date), starttime))
      WITH CLUSTERING ORDER BY (starttime DESC);


    CREATE TABLE xroadlog(
      imei ascii,
      date ascii,
      dtime timestamp,
      stime timestamp,
      xroadid ascii,
      xroadcode ascii,
      xroadname ascii,
      haltduration long,
      speed float,
      location ascii,
      latitude ascii,
      longitude ascii,
      logtime timestamp,
      PRIMARY KEY ((imei, date), dtime))
      WITH CLUSTERING ORDER BY (dtime DESC);


    CREATE TABLE travellog();
      imei ascii,
      date ascii,
      starttime timestamp,
      start_latitude ascii,
      start_longitude ascii,
      start_location ascii,
      endtime timestamp,
      end_latitude ascii,
      end_longitude ascii,
      end_location ascii,
      travel_duration long,
      avgspeed float,
      distance float,
      maxspeed float,
      alerttime timestamp,
      logtime timestamp,
      PRIMARY KEY ((imei, date), starttime))
      WITH CLUSTERING ORDER BY (starttime DESC);


    CREATE TABLE loggap();
      imei ascii,
      date ascii,
      type ascii,
      starttime timestamp,
      start_latitude ascii,
      start_longitude ascii,
      start_location ascii,
      endtime timestamp,
      end_latitude ascii,
      end_longitude ascii,
      end_location ascii,
      alerttime timestamp,
      logtime timestamp,
      PRIMARY KEY ((imei, date), starttime))
      WITH CLUSTERING ORDER BY (starttime DESC);