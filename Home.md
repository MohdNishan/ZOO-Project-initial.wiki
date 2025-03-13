
# Available Tests in run.sh

This page lists the tests currently available in the run.sh script for validating WPS services in ZOO-Project. These tests include both KVP and POST requests.

## Available Tests
| Test Type | Request | Implemented |
|-----------|---------|--------------|
| KVP       | GetCapabilities | ✅ |
| KVP       | DescribeProcess | ✅ |
| POST      | Execute (ijson_o) | ✅ |
| POST      | Execute (igml_o) | ✅ |
| POST      | Execute (ir_o) | ✅ |
| POST      | Execute (ir_or) | ✅ |
| POST      | Execute (irb_o) | ✅ |
| POST      | Execute (irb_or) | ✅ |
| POST      | Execute (ir_o_async) | ✅ |
| POST      | Execute (ir_or_async) | ✅ |
| POST      | Execute (irb_o_async) | ✅ |
| POST      | Execute (irb_or_async) | ✅ |
# 




# ZOO-Project Tests (`test_zoo.py`)

The `test_zoo.py` script contains automated tests to verify the behavior of the WPS services in ZOO-Project. The tests cover:
- ✅ Successful `GetCapabilities`, `DescribeProcess`, and `ExecuteProcess` requests.
- ❌ Error cases like malformed XML, missing parameters, and invalid identifiers.
- 🏎️ Performance tests for concurrent and high-load requests.

### **Implemented Tests vs `run.sh`**
Below is a comparison of available tests in `run.sh` and their implementation in `test_zoo.py`:

| Test Type | Request | Implemented in `test_zoo.py` |
|-----------|---------|------------------------------|
| KVP       | GetCapabilities | ✅ `test_get_capabilities_success` |
| KVP       | DescribeProcess | ✅ `test_describe_process_success` |
| POST      | Execute (ijson_o) | ✅ `test_execute_process_success` |
| POST      | Execute (igml_o) | 🚧 Not explicitly tested |
| POST      | Execute (ir_o) | ✅ `test_execute_process_success` |
| POST      | Execute (ir_or) | 🚧 Not explicitly tested |
| POST      | Execute (irb_o) | 🚧 Not explicitly tested |
| POST      | Execute (irb_or) | 🚧 Not explicitly tested |
| POST      | Execute (ir_o_async) | ✅ `test_execute_process_async` |
| POST      | Execute (ir_or_async) | 🚧 Not explicitly tested |
| POST      | Execute (irb_o_async) | 🚧 Not explicitly tested |
| POST      | Execute (irb_or_async) | 🚧 Not explicitly tested |

