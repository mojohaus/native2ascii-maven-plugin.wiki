Note, that this target is not covered by eclipse lifecycle.
      
      <plugin>
        <groupId>org.codehaus.mojo</groupId>
        <artifactId>native2ascii-maven-plugin</artifactId>
        <version>2.0-SNAPSHOT</version>
        <executions>
          <execution>
            <id>utf8-to-latin1</id>
            <goals>
              <goal>inplace</goal>
            </goals>
            <phase>process-resources</phase><!-- default -->
            <configuration>
              <dir>${project.build.testOutputDirectory}/localized.properties</dir><!-- must be set -->
              <encoding>${project.build.sourceEncoding}</encoding><!-- default -->
              <includes>
                <include>**/*.properties</include><!-- default -->
              </includes>
              <excludes>
                <exclude></exclude><!-- nothing by default -->
              </excludes>
            </configuration>
          </execution>
        </executions>
      </plugin>
