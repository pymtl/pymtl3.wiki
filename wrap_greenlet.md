
      # Override
      def _wrap_greenlet( s ):
        import greenlet
        import py.code

        schedule = s._schedule_list
        tmp_list = []
        nblks = len(schedule)

        unroll_blks = "; ".join( map( "blk{0} = schedule[{0}]".format,
                                      xrange(nblks) ))

        greenlet_template = """
          def loop_wrap{0}():
            while True:
              blk{0}()
              greenlet.greenlet.getcurrent().parent.switch()
        """

        loop_wraps = "".join( [ greenlet_template.format(i) \
                                  for i in xrange(nblks) ] )

        wrap_greenlets = "; ".join( map( "greenlet{0} = greenlet.greenlet( loop_wrap{0} )".format,
                                         xrange(nblks) ) )

        switch_template = """
          def switch_wrap{0}():
            greenlet{0}.switch()

          tmp_list.append( switch_wrap{0} )
        """

        switch_wraps = "".join( [ switch_template.format(i) \
                                  for i in xrange(nblks) ] )

        gen_greenlet_src = py.code.Source("""
          # Unroll all upblks
          {unroll_blks}

          # Create tons of loop_wraps
          {loop_wraps}

          # Wrap the loop_wraps with greenlets
          {wrap_greenlets}

          # Create tons of switch_wraps and add them to tmp_list
          {switch_wraps}
        """.format( **vars() ) )

        exec gen_greenlet_src.compile() in locals()

        s._schedule_list = tmp_list