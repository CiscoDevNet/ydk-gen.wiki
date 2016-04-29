```c++
namespace ydk {
namespace bgp {
class AfiSafi {
	public:
		std::string afi_safi_name;
};
class AfiSafis {
	public:
		std::vector<std::unique_ptr<AfiSafi>> afisafi;
};
class Global {
	public:
		std::unique_ptr<AfiSafis> afisafis;
};
class Bgp {
	public:
		std::unique_ptr<Global> global;
};
}
}
```
## Draft proposal
Below is a draft proposal containing ideas on how to model the YDK C++ bindings corresponding to the input Yang. All of the below is subject to change based on our continuing discussion.

### Name
YDK-CPlusPlus/ydk-cplusplus or YDK-Cpp/ydk-cpp. Any other ideas ?

### Modules
 - Each Yang module corresponds to a C++ header and has its own C++ namespace
 - Yang Sub-modules consumed by parent modules (similar to YDK-Py approach)

### List and container
 - Lists and containers are modeled as classes (similar to YDK-Py)
 - Parent container of a list contains a C++ ```list``` of the list class objects (similar to ```YList``` in YDK-Py)

### Groupings
 - One idea is to model groupings as C++ macros and use them as macro invocations wherever needed
 - [Here is an example of how this could look like](http://gitlab.cisco.com/abhirame/ydk-cplusplus/blob/master/ydk/models_grouping/bgp/bgp.h)

### Leaf and leaf-list
 - Leaf is modeled as a member variable of the classes
 - Leaf-list is modeled as a C++ list

### Data-types
 - Defining data-types is crucial in C++ since it is statically typed
 - Each basic Yang type needs a corresponding type in YDK-CPlusPlus
   - integer --> ```int8, int16, int32, uint32``` etc
   - string --> ```std::string```
   - boolean --> ```bool```
   - enumeration --> ```enum class```
   - bits --> ```enum class```
   - binary --> C++ array like ```uint8[SIZE]```
   - leafref --> type of the leaf being referred to
   - identityref --> instance of the identity class. Identities modeled as C++ classes (similar to YDK-Py)
   - empty --> ```bool```
   - union --> C++ ```union```
   - instance-identifier --> ??

### Nested vs non-nested classes
- Nested C++ classes
   - Pros:
     - naming of the classes becomes easy and will be consistent with the naming in YDK-Py. To declare a nested class in an app would look something like: ```auto obj = Bgp::Global::AfiSafi::ApplyPolicy::Config{};```
   - Cons:
     - cannot be forward declared
     - to use them in a header, need to include the header in which the class is declared - reduces speed and performance
- Non-nested classes
   - Pros:
     - classes can be forward declared
     - the C++ bindings become easier to read
   - Cons:
     - naming becomes an issue. We would need to concatenate the names of all the parents of the class. So, we will have classes with names like: ```BgpGlobalAfiSafiApplyPolicyConfig``` and ```BgpGlobalAfiSafiApplyPolicyState```
- Based on this, non-nested classes may be the least worst option


### Memory ownership
- Very important consideration in C++
- App should allocate and own all the memory. Generated YDK C++ classes will mostly contain pointers as members (except for C++ members of type int, std::string, bool etc, which will not be pointers)
- All the generated YDK classes should only contain unique_ptr’s (pointers) to the actual memory which the app will allocate and use
- Promote the use of C++11 ```unique_ptr``` which takes care of memory management to allocate memory

## Git repo
 - Some hand-written YDK C++ bindings are available at: http://gitlab.cisco.com/abhirame/ydk-cplusplus/tree/master
 - I have [gone with non-nested classes](http://gitlab.cisco.com/abhirame/ydk-cplusplus/blob/master/ydk/models/bgp/bgp.h) in this draft
 - Included is how [using macros for groupings would look like](http://gitlab.cisco.com/abhirame/ydk-cplusplus/blob/master/ydk/models_grouping/bgp/bgp.h)
 - Please add any comments or suggestions to the code directly or as comments on this issue