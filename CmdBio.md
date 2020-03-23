# Command Line BioGears

The cmd_bio utility is a helper function that wraps a lot of smaller targets that have been traditionally included in the legacy BioGears build systems. The following table breaks down use cases for cmd_bio.

```
  cmd_bio [GENDATA] [GENSTATES] [VERIFY] [GENTABLES] [VERSION]
          [THREADS N]
          [VALIDATE] [ [drug|patient|system|all ]...]
          [TEST [cdm bge]...] [SCENARIO [FILE] ]
```

This project is a command line implementation of BioGears for processing Scenario files it also had the ability to run Circuit Test and control threading. The system will execute as many command line arguments as you give in a predetermined order

**GENDATA**: Generate Data XMLs from CSV files located in the runtime directory.

**GENSTATES**: Generate Stabalized Patient States for all Patients

**VALIDATE**: Run one ore more validate senarios arguments include drug,patient,system or all. Where VALIDATE all is the same as providing the following VALIDATE drug patient system VERIFY

**VERIFY**: Run Verification.config

**THREADS**: Takes and Integer to control the number of threads the pool will run when running multiple scnearios.

**TEST**: Run a series of predetermined Circuit Test. arguments are cdm or bge

**SCENARIO**: Takes a number of files which will be loaded and run. Global settings in the files will overwrite previous entires.

Examples

`cmd_bio THREADS 1 GENDATA GENSTATES`   -- Generate Data and States 

`cmd_bio TEST cdm VALIDATE all      `   -- Run CDM Test followed by all validations 

`cmd_bio SCENARIO RunBGETest.config `   -- Readin RunBGETest.config and process it

## Help
The BioGears build system provides a helpful STAGE target to run cmakes fixup_bundle utility for consolidating all e   xternal DLLs to a single runtime directory. This is intended to assist users in avoiding putting all of their third     party development DLLs in their system path.

After BioGears has completed building run the STAGE target one time to ensure all the third party DLLS will be moved     in to the output directory before attempting to launch the application. This functionality should only needed to be     run once per build configuration.