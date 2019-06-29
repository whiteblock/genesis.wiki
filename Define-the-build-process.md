# Prerequisites
We suggest looking over the documentation of useful functions before continuing. These functions are extremely useful and often required in the implemention of support for your protocol! Here are some links to them:

* [github.com/whiteblock/genesis/protocols/helpers](https://godoc.org/github.com/whiteblock/genesis/protocols/helpers)
Helpers provides many fast and tested functions to assist you in the fast development of your library. It is worth noting that
all functions in this library which end in "Con" are concurrent functions, meaning that the executions of the function passed into it will often times be executed in random order and in parallel. Take standard shared data precautions if you perform any writes to an outside variable inside of these functions. 

* [github.com/whiteblock/genesis/ssh](https://godoc.org/github.com/whiteblock/genesis/ssh)
Provides many helpful functions for execution of commands on the nodes or on the host server

* [github.com/whiteblock/genesis/state](https://godoc.org/github.com/whiteblock/genesis/state)
Provides a state store, which will be shared with other submodules/build processes. Everything exposed with the SetExt fn, will be
availible to external modules, while everything in Set will only be availible internally.

* [github.com/whiteblock/genesis/util](https://godoc.org/github.com/whiteblock/genesis/util)
Provides some useful general purpose functions, especially the fn `LogError`, which you will want to use often.

* [github.com/whiteblock/genesis/testnet](https://godoc.org/github.com/whiteblock/genesis/testnet)
Provides some more extra information and functionality. 


# DOs
* Use the logrus library to show a lot of logs in `TRACE` or `DEBUG` mode

* Have many areas where you bump the build progress and change the build stage. This makes your library more user friendly.

* If you must ignore an error from a command, leave a comment explaining why. (Otherwise it will look like an error)

* Use as many helper functions as possible. 


# DO NOTs 
* Write to a file, outside of the functions provided by `BuildState`. 
	`BuildState` provides io in a safe manner for concurrent builds and will clean up the files after the
	build is completed. Protocol state is not allowed to persist between different testnets. 

* Update any variable in the Testnet object given to the build.

* Use `sudo` in any command which is run on the server. On the node is fine, but not suggested for compatibility reasons.

# Build Progress
The exposed build progress may be moved forward by using `tn.BuildState.IncrementBuildProgress()`,
in the beginning of your program you must define the number of times you will call this function in your code, using the function `tn.BuildState.SetBuildSteps`. It is also suggested to expose the current build stage using the `tn.BuildState.SetBuildStage` for the users. This also can help during the debugging process, as it helps to narrow down the location of failure. 

# Custom configuration files.
The best practice for configuration files is to place their templates inside of your resources folder. 
By using a template, you allow for the insertion of runtime generated values,
 and the ability for users to use their own custom configuration templates as well. 
 For these templates, we use [mustache](http://mustache.github.io/mustache.5.html) files, 
 with [this](https://godoc.org/github.com/hoisie/mustache) library.

# Starting the protocols main process (the daemon process)
For full functionality, start the main process using the ssh client's `DockerRunMainDaemon` function. The command run in this function
call does not need to ever complete. 

# Executing the same command on every node
The helpers function `helpers.AllNodeExecCon` can be used to quickly execute a command on every node. 
The given function is provided with the arguments `client ssh.Client, server *db.Server, node ssh.Node` and can return 
an error, which will be correctly propogaed outwards and to any polling users. The client argument provides the interface on which
you execute commands. The server argument provides details about the server which the node resides on, you will rarely need this. The node argument provides details about the node for which the call of the function corresponds to.

# Suggested info to expose
These steps are optional, but highly recommended. All information is exposed by using the `SetExt` 
function call provided by `tn.BuildState`. 
* RPC port under the key "port"
* List of created accounts under the key "accounts"
* Key pairs of the accounts using the account's address as the key for each pair.

# Retrieving your configuration file/template
The best way to read your configuration template is with the `helpersGetBlockchainConfig` function. Using this functions to retrieve the file will allow for users to provide their own override of the config file or template file. Which is very useful. Avoid trying to read from
any resource file directly, as this may cause your library to break in the future. If you wish to prevent users from being able to override the resource, you may use the `helpers.GetStaticBlockchainConfig` function instead, however, the use cases for this are fairly rare.

# Non-uniform configuration files
The CreateConfigs family of functions can be used for cases where you would like to generate a different configuration file for each node based on the given information about that node. The byte array the given functor returns will be writen to the proper place on the node. No action will be taken if the byte array is nil. This can be useful if you wish to exclude certain nodes. 