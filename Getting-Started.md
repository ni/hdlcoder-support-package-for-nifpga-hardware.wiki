Use [HDL Coder Support Package for NI FPGA Hardware](./Home) to
transform HDL compatible models within the MathWorks Simulink®
environment into NI FPGA hardware bitfiles.

Before you begin, ensure you are running [supported versions of MATLAB
and Simulink](./Compatibility-Considerations) and install and
activate [all required software](./Installation-Instructions).

1.  In the MATLAB command line, enter the following command to set
    LabVIEW as a synthesis tool for the NI FPGA Bitfile Generation
    workflow in a MATLAB environment session:
    `hdlsetuplabviewversion(“<LabVIEWVersion>”)`

    **Note:** An example of a valid command is
    `hdlsetuplabviewversion("2019")`.
    
    **Tip:** The `hdlsetuplabviewversion` function changes the system
    path and system environment variables for only the current MATLAB®
    session. To execute `hdlsetuplabviewversion` programmatically when
    MATLAB starts, add `hdlsetuplabviewversion` to your startup.m
    script.

2.  In the Simulink editor, open the model you want to convert into an
    NI FPGA Bitfile.

    **Note:** For Simscape models, use the [Simscape HDL Workflow
    Advisor](https://in.mathworks.com/help/simscape/ug/generate-hdl-code-using-the-simscape-hdl-workflow-advisor.html)
    to convert an existing model into a Simulink HDL Implementation
    model.

3.  Click **Workflow Advisor**. For more information on Worflow Advisor,
    refer to [Getting Started with the HDL Workflow
    Advisor](https://mathworks.com/help/hdlcoder/ug/using-the-hdl-workflow-advisor-window.html).

4.  In the **Target Device and Synthesis Tool** task, perform the
    following actions:
    1.  Specify the **Target Workflow** as NI FPGA Bitfile Generation.
    2.  Specify the **Target Platform** as one of the [supported NI FPGA
        targets](./Hardware-Support).
        **Note:** The **Synthesis Tool** is automatically set to
        LabVIEW. The **Tool version** is set based on the version number
        used in the `hdlsetuplabviewversion ` command.
    3.  Click **Run This Task**.

5.  In the **Set Target Reference Design** task, click **Run This
    Task**.

6.  In the **Set Target Interface** task, perform the following
    actions:
    1.  Map the input and output ports to board I/O or software
        interfaces(Register).
    2.  Click **Run This Task**.

7.  In **Set Model Clock Frequency** task, perform the following
    actions:
    1.  Set the Desired Model Clock Frequency.
    2.  Click **Run This Task**.

8.  In **Check Model Settings** task, perform the following actions:
    1.  Click **HDL Code Advisor** to open HDL Code Advisor in a
        separate window.
    2.  Click **Run This Task**.
        **Note:** Clicking **Run This Task** does not automatically open
        the **HDL Code Advisor** checks. HDL Code Advisor can run
        additional HDL code generation compatibility checks not covered
        in this task. For more information, refer to [Model
        configuration
        checks](https://www.mathworks.com/help/hdlcoder/ug/overview-of-checks-in-the-hdl-model-checker.html#mw_d9100f16-6d23-4825-bcd7-680b07f81ed2).

9.  In the **Set HDL Options** task, perform the following actions:
    1.  Click **HDL Code Generation Settings.**
    2.  In the HDL Coder Configuration Parameters dialog box, set the
        **Language** as VHDL and set **Reset Type** as Asynchronous.
    3.  Click **OK** to close HDL Coder Configuration Parameters dialog
        box.
    4.  Click **Run This Task**.

10. In the **Select Compile Server** task, perform the following
    actions:
    1.  Click **Select Compile Server**.
    2.  In the Select Compile Server dialog box, choose the compile
        server.
        **Note:** For more information on compile server options, click **Help**.
    3.  Click **OK** to close the Select Compile Server dialog box.
    4.  Click **Run This Task**.

11. In the **Set Compile Options** task, perform the following actions:
    1.  Click **Xilinx Compile Options**.
    2.  In the Xilinx Compile Options dialog box, specify the compile
        options.
        **Note:** For more information on compile options, refer to
        [Xilinx Options Page for
        Vivado](https://www.ni.com/docs/en-US/bundle/labview-fpga-module/page/lvfpgadialog/fpga_build_spec_xilinxvivado_db.html).
    3.  Click **OK** to close the Xilinx Compile Options dialog box.
    4.  Click **Run This Task**.

12. In the **Create Project** task, click **Run This Task**.
    1.  This task generates a LabVIEW project for use in advanced
        customizations. The LabVIEW project file path location is
        displayed in the Result pane.

13. In the **Compile Project** task, click **Run This Task**.
    1.  This task generates a .lvbitx file. The bitfile file path
        location is displayed in the Result pane or in the external
        console window.
        **Note:** For more information on importing the bitfile into
        VeriStand, refer to [Interfacing with bitfile](./Interfacing-With-Bitfile).