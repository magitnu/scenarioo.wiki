Labels are a list of strings that adhere to the following regular Expression: 

**^[ a-zA-Z0-9_-]+$** 

They can be set on a Use Case, Scenario, Step (inside StepDescription) and a Page.

    ...
    <step>
    <page>
        <name>contentPage.jsp</name>
        <details/>
        <labels>
            <label>page-label1</label>
            <label>page-label2</label>
        </labels>
    </page>
    ...