## How to compare libhdfs headers
```
diff -u src/native/exception.h ~/Code/hadoop-2.7.1-src/hadoop-hdfs-project/hadoop-hdfs/src//main/native/libhdfs/exception.h
diff -u src/native/hdfs.h ~/Code/hadoop-2.7.1-src/hadoop-hdfs-project/hadoop-hdfs/src//main/native/libhdfs/hdfs.h
diff -u src/native/hdfs_test.h ~/Code/hadoop-2.7.1-src/hadoop-hdfs-project/hadoop-hdfs/src//main/native/libhdfs/hdfs_test.h
diff -u src/native/jni_helper.h ~/Code/hadoop-2.7.1-src/hadoop-hdfs-project/hadoop-hdfs/src//main/native/libhdfs/jni_helper.h
diff -u src/native/native_mini_dfs.c ~/Code/hadoop-2.7.1-src/hadoop-hdfs-project/hadoop-hdfs/src//main/native/libhdfs/native_mini_dfs.c
diff -u src/native/native_mini_dfs.h ~/Code/hadoop-2.7.1-src/hadoop-hdfs-project/hadoop-hdfs/src//main/native/libhdfs/native_mini_dfs.h
diff -u src/native/platform.h ~/Code/hadoop-2.7.1-src/hadoop-hdfs-project/hadoop-hdfs/src//main/native/libhdfs/os/posix/platform.h
```