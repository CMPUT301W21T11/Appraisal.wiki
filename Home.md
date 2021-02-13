<h1 align="center">Appraisal wiki</h1>
<h3 align="center">Team 11, CMPUT301</h3>

<h3>1. Members</h3>
<ul>
    <li>Danh Nguyen</li>
    <li>Steven Heung</li>
    <li>Justin Monteza</li>
    <li>Ayman Abdelfattah</li>
    <li>Raamish Naveed</li>
    <li>Urvi Patel</li>
    <li>Mazen ElBaz</li>
</ul>

<h3>2. Project initiation guidelines</h3>
<ul>
    <li>Android SDK as follow <a href="https://developer.android.com/distribute/best-practices/develop/target-sdk">here</a>. A the time of written (Feb 2021), reccomend API level 30.</li>
    <li>For compatibility between Android Studio and Intellij, setting as follow <a href="https://stackoverflow.com/questions/62678785/android-support-plugin-for-intellij-idea-or-android-studio-cannot-open-this-pr/65453722">here</a>.</li>
    <li>.gitignore should include at least:
        <ul><br>
            <li>.idea/ </li>
            <li>gradle/wrapper/</li>
            <li>gradle.properties</li>
            <li>settings.gradle</li>
            <br>
        </ul>
    </li>
    <li>Java SDK either 14.0 or higher, or 8.0 for legacy support.</li>
</ul>

<h3>3. Contribution guidelines</h3>
<ol>
    <li>Pull the latest <u>version-branch</u> (i.e. v2.1)</li>
    <li>Create a new branch to implement a feature. Naming branch according to the feature is recommended.</li>
    <li>Create a new pull request <u>to the version-branch (not <i>master</i>)</u> when finished. </li>
    <li>Do not make direct change (merge, edit) to the version-branch or the <i>master</i> branch.</li>
</ol>

<h3>4. Version releasing guidelines</h3>
<ol>
    <li>Test the project thoroughly.</li>
    <li>Commit a version release checkpoint, marked as RELEASE Vx.x</li>
    <li>Merge to <i>master</i>.</li>
    <li>Do not delete the branch.</li>
    <li>Branch from <i>master</i> for next version.</li>
</ol>