#CQL Schema for Alert Log Tables

    CREATE TABLE speedalert(
      imei ascii,
      date ascii,
      dtime timestamp,
      stime timestamp,
      speed float,
      locationid ascii,
      locationname ascii,
      latitude ascii,
      longitude ascii,
      roadid ascii,
      roadname ascii,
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
      locationid ascii,
      locationname ascii,
      latitude ascii,
      longitude ascii,
      roadid ascii,
      roadname ascii,
      logtime timestamp,
      PRIMARY KEY ((imei, date), dtime))
      WITH CLUSTERING ORDER BY (dtime DESC);
    create index turnalert_roadid on turnalert(roadid);

    CREATE TABLE distancelog(
      imei ascii,
      date ascii,
      starttime timestamp,
      endtime timestamp,
      avgspeed float,
      distance float,
      maxspeed float, 
      logtime timestamp,
      PRIMARY KEY ((imei, date), starttime))
      WITH CLUSTERING ORDER BY (starttime DESC);


    CREATE TABLE xroadlog(
      imei ascii,
      date ascii,
      dtime timestamp,
      stime timestamp,
      roadid ascii,
      roadname ascii,
      haltduration int,
      speed float,
      locationid ascii,
      locationname ascii,
      latitude ascii,
      longitude ascii,
      logtime timestamp,
      PRIMARY KEY ((imei, date), dtime))
      WITH CLUSTERING ORDER BY (dtime DESC);


    CREATE TABLE travellog(
      imei ascii,
      date ascii,
      starttime timestamp,
      startlatitude ascii,
      startlongitude ascii,
      startlocationid ascii,
      startlocationname ascii,
      endtime timestamp,
      endlatitude ascii,
      endlongitude ascii,
      endlocationid ascii,
      endlocationname ascii,
      duration int,
      avgspeed float,
      distance float,
      maxspeed float,
      logtime timestamp,
      PRIMARY KEY ((imei, date), starttime))
      WITH CLUSTERING ORDER BY (starttime DESC);


    CREATE TABLE nightlog(
      imei ascii,
      date ascii,
      starttime timestamp,
      startlatitude ascii,
      startlongitude ascii,
      startlocationid ascii,
      startlocationname ascii,
      endtime timestamp,
      endlatitude ascii,
      endlongitude ascii,
      endlocationid ascii,
      endlocationname ascii,
      duration int,
      avgspeed float,
      distance float,
      maxspeed float,
      logtime timestamp,
      PRIMARY KEY ((imei, date), starttime))
      WITH CLUSTERING ORDER BY (starttime DESC);



    CREATE TABLE gaplog(
      imei ascii,
      date ascii,
      type ascii,
      starttime timestamp,
      startlatitude ascii,
      startlongitude ascii,
      startlocationid ascii,
      startlocationname ascii,
      endtime timestamp,
      endlatitude ascii,
      endlongitude ascii,
      endlocationid ascii,
      endlocationname ascii,
      logtime timestamp,
      PRIMARY KEY ((imei, date), starttime))
      WITH CLUSTERING ORDER BY (starttime DESC);