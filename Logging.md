One can easily use and extend our logging API. Our logger functions and classes exist in *src/stats.py* file. The following classes are the most frequent used in the existing code:


    class Stats:
            |- class TimestampLogger
            |- class Counter

The following methods are the most important for using *Stats.TimestampLogger* to log gyro rate values:

Instantiation of the logger object with *measurement_folder* argument to put the results into and the logger name "gyro_rate_logger":

    stat = stats.Stats(subfolder=measurement_folder)
    gyro_rate_logger = stat.new_logger("gyro_rate_logger")

We can add any timestamp-value pair to the logger object as following:

    gyro_rate_logger.timestamp(timestamp=123, value=0)

Once we stop the logger:

    stat.stop_logging()

 the timestamp-value data will be stored within the *measurement_folder* that we have specified.