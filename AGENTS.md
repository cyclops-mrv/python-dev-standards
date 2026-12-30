# Python code running

* Encapsulate python code runds depending on environment variables with `op run --env-file .env -- uv run`

# Naming conventions

* Use snake_case for variable names
* Use snake_case for function names
* Use PascalCase for class names
* Use snake_case for class method names
* Use snake_case for property names

# Private object names

Follow Python convention on naming private objects and assign names starting with an underscore to:

* functions not used outside of a module
* classes not used outside of a module
* class properties not accessed from ourside of a class

# Errors handling

* Report all catched errors with logger.exception() method.
* If mutltiple input files are processed, a failure in processing a single file
  should stop processing of other files. In other words don't trap errors within
  a single file processing code but only on the whole set processing level.

# Logging

* Assure log messages are forwarded to the prefect logger.

# CLI interface

* Define all CLI scripts as uv.scripts in pyproject.toml
* Do not include `if __name__ == "__main__": main()` in the files defining the CLI scripts.
  Use project.scripts in pyproject.toml instead.
* If the script keeps local copy of the data, include the optional --force-download parameter
  but avoid the --skip-download one.
* When unpacking argparse arguments into the processing function call
  use the `**vars(arguments)` syntax instead of `parameter_name=arguments.argument_name` syntax
  and keep the processing function parameter names in line with the CLI argument names.
* Define the main processing function called after the CLI parameters parsing as a prefect flow.
