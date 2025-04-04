# ZOO-Project Testing Documentation

This page documents the automated tests for validating WPS services in ZOO-Project. These tests ensure compliance with WPS standards and help detect potential issues. The tests cover:
- ✅ Successful `GetCapabilities`, `DescribeProcess`, and `ExecuteProcess` requests.
- ❌ Error cases like malformed XML, missing parameters, and invalid identifiers.
- 🏎️ Performance tests for concurrent and high-load requests.

---

## **Available Tests in `run.sh`**
The `run.sh` script includes the following tests for WPS services:

| Test Type | Request | Implemented in `run.sh` |
|-----------|---------|----------------------|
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

---

## **Implemented Tests in `test_zoo_1.py`**
The `test_zoo_1.py` script automates API testing and expands on the tests covered in `run.sh`. It includes additional tests for concurrency, schema validation, and various error scenarios. Below is a comparison:

| Test Type | Request | Implemented in `test_zoo.py` |
|-----------|---------|------------------------------|
| KVP       | GetCapabilities | ✅ `test_get_capabilities_success` |
| KVP       | DescribeProcess | ✅ `test_describe_process_success` |
| POST      | Execute (ijson_o) | ✅ `test_execute_process_success` |
| POST      | Execute (igml_o) | ✅ `test_execute_process_igml_o` |
| POST      | Execute (ir_o) | ✅ `test_execute_process_success` |
| POST      | Execute (ir_or) | ✅ test_execute_process_ir_or |
| POST      | Execute (irb_o) | ✅ test_execute_process_irb_o |
| POST      | Execute (irb_or) | ✅ test_execute_process_irb_or |
| POST      | Execute (ir_o_async) | ✅ `test_execute_process_async` |
| POST      | Execute (ir_or_async) | ✅ test_execute_process_ir_or_async |
| POST      | Execute (irb_o_async) | ✅ test_execute_process_irb_o_async |
| POST      | Execute (irb_or_async) | ✅ test_execute_process_irb_or_async|
| Concurrency | Multiple GetCapabilities Requests | ✅ `test_concurrent_get_capabilities` |
| Concurrency | High-load GetCapabilities Requests | ✅ `test_high_load_get_capabilities` |
| Error Handling | GetCapabilities with multiple services | ✅ `test_get_capabilities_invalid_services` |
| Error Handling | Malformed XML Request | ✅ `test_malformed_xml_request` |
| Error Handling | Missing KVP Parameter | ✅ `test_missing_kvp_parameter` |
| Error Handling | Invalid KVP Request | ✅ `test_invalid_kvp_request` |
| Error Handling | Missing Inputs in ExecuteProcess | ✅ `test_execute_process_missing_inputs` |
| Error Handling | Invalid Input Format | ✅ `test_execute_process_invalid_input_format` |
| Validation | XML Schema Validation | ✅ `test_validate_xml_schema` |
| Utility | Get Process List | ✅ `test_get_process_list` |

---

## Migrated Tests to WPS 2.0 in test_zoo_2.py
The test_zoo_1.py tests for WPS 1.0 have been migrated to test_zoo_2.py for WPS 2.0. The following tests are included:

| Test Type | Request | Implemented in `run.sh` |
|-----------|---------|----------------------|
| KVP       | GetCapabilities | ✅ `test_get_capabilities_success`|
| KVP       | DescribeProcess | ✅ `test_describe_process_success`|
| POST      | Execute (ir_or) | ✅ `test_execute_process`|
| POST      | Execute (irb_o) | ✅ `test_execute_process`|
| POST      | Execute (irb_or) | ✅ `test_execute_process`|
| POST      | Execute (ir_or_async) | ✅ `test_execute_process`|
| POST      | Execute (irb_o_async) | ✅ `test_execute_process`|
| POST      | Execute (irb_or_async) | ✅ `test_execute_process`|     

These tests are now fully integrated into the WPS 2.0 framework, ensuring compatibility and correctness.

