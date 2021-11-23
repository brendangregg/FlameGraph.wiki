Gavin@LAPTOP-2T7L8K8J MINGW64 /d/go-workspace/src/xxxx (v_2.0)
$ go-torch -u http://192.168.10.146:6060 -f test_go.svg
INFO[15:46:11] Run pprof command: go tool pprof -raw -seconds 30 http://192.168.10.146:6060/debug/pprof/profile
FATAL[15:46:41] Failed: could not generate flame graph: fork/exec D:\go-workspace\src\github.com\FlameGraph\flamegraph.pl: %1 is not a valid Win32 application.

Gavin@LAPTOP-2T7L8K8J MINGW64 /d/go-workspace/src/xxxx (v_2.0)
$ perl -v

This is perl 5, version 32, subversion 1 (v5.32.1) built for x86_64-msys-thread-multi

Copyright 1987-2021, Larry Wall

Perl may be copied only under the terms of either the Artistic License or the
GNU General Public License, which may be found in the Perl 5 source kit.

Complete documentation for Perl, including FAQ lists, should be found on
this system using "man perl" or "perldoc perl".  If you have access to the
Internet, point your browser at http://www.perl.org/, the Perl Home Page.
