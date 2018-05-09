What is the difference between bello, pello, and cello?

Bello is the hello world program output of a bash code, Pello is the hello world output of a python code and Cello is the hello world output of C program.  
 
What is source code?
Source code is human-readable instructions to the computer, which describe how to perform a computation. Source code is expressed using a programming language.
 
What is natively compiled code?  Interpreted code? Byte compiled code?

Natively compiled code is code written in the form of software which is written in a programming language that compiles to machine code, with a resulting binary executable file.

Interpreted code is code written that doesn't compile to machine code. Bash and Python are examples. Basically you have to implement the code step by step by a language interpreter or a language virtual machine. It's also non-architecturally specific, which means you designate every path you want it to follow. It is written in two forms: raw or byte compiled programs. Raw doesn't need to be compiled at all and can be executed directly by the interpreter. Byte compiled can be compiled into byte code and then executed by the language virtual machine. Programs written in shell scripting languages, like bash, are raw-interpreted. Hence, you only need to make the file with source code executable and run it

Byte compiled code is code is similar to raw interpreted code. byte compiled code, is not humanly readable, and runs faster than humanly readable code. You can transform humanly readable code into byte compiled code by running one of the compile commands such as byte-compile-file. I had to google this because the Redhat Developers guide is pretty vague.

How do you make a software license?

Create a LICENSE file using the command:
$ cat /tmp/LICENSE

You should include a disclaimer in there based off of the Redhat's guide, because it is for instructional purposes and it helps include a layer of legality. This one works best and is straight from the Redhat Developers guide. 

#####This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program.  If not, see <http://www.gnu.org/licenses/>.####

 
What is the purpose of each of the directories listed below:
 
BUILD: When packages are built, various %buildroot directories are created here. This is useful for investigating a failed build if the logs output do not provide enough information.

RPMS: Binary RPMs are created here, in subdirectories for different architectures, for example in subdirectories x86_64 and noarch.

SOURCES: Here, the packager puts compressed source code archives and patches. The rpmbuild command looks for them here.

SPECS: The packager puts SPEC files here.

SRPMS: When rpmbuild is used to build an SRPM instead of a binary RPM, the resulting SRPM is created here.
