# Foreward

Doing routes and such is difficult.  The following is one alternative to using RDM tools for doing routes.

# MAD code

MAD does routes very nicely, so might as well make use of it.

1. Create a separate instance of MAD and associated venv
2. Run it to create the proper tables in the database
3. Transfer over the spawnpoints from RDM to MAD via queries below
4. Create the geofences in MAD
5. Create the areas in MAD
6. Calculate routes in MAD
7. Transfer routes back to RDM
8. Check lap times for route
9. Iterate if needed, adjust geofences in MAD, recalc routes and put into RDM

# Queries to transfer spawnpoints from RDM to MAD

MAD stores data in timestamps and RDM stores times in epoch seconds.  MAD tth time is in "minutes:seconds" from top of hour and RDM stores times in seconds from top of hour.

I used access to link in the MAD trs_spawn table and RDM spawnpoints table.  Then I made a query to take the data from RDM to MAD.  You will of course need to adjust queries to how you name them, below is what I used.

`INSERT INTO [MAD-trs_spawn] ( spawnpoint, latitude, longitude, calc_endminsec )
SELECT [RDM-spawnpoint].id, [RDM-spawnpoint].lat, [RDM-spawnpoint].lon, IIf(IsNull([RDM-spawnpoint].despawn_sec),Null,Right('000' & Int([RDM-spawnpoint].despawn_sec/60),2) & ':' & Right('000' & [RDM-spawnpoint].despawn_sec Mod 60,2)) AS endtime
FROM [RDM-spawnpoint];`